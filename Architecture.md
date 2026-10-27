# Architecture

## Design direction

Nora is evolving from a PHP framework foundation toward a PHP-first reactive full-stack framework. Its target architecture combines a conventional server-side application core with a first-party reactive UI runtime.

The architecture should remain modular and testable. Avoid introducing unnecessary abstractions or coupling all applications to the reactive UI engine.

## Target layers

### 1. Application core

Responsibilities include application bootstrap, configuration, dependency injection, routing, middleware, HTTP request/response handling, exception handling, and logging.

### 2. Application and domain code

Controllers, services, validation, repositories, database operations, and authorization policies belong in explicitly defined application or framework layers. UI components must not bypass security or call infrastructure in uncontrolled ways.

### 3. Rendering and component layer

The target design includes PHP components, server-side rendering, template output escaping, component identity, and a coherent state model.

### 4. Reactive protocol

The framework must define a protocol for event requests, action identifiers, validated arguments, authorized execution, state transitions, rendered updates, and error responses.

### 5. Browser runtime

A first-party runtime manages event bindings, safe transport, local interaction state, response handling, DOM updates, and component coordination. It is a framework-managed runtime rather than an application-managed island system.

### 6. Infrastructure

Database drivers, sessions, caches, logging adapters, queues, and AI provider adapters should be replaceable through stable contracts where useful.

## Dependency rules

- HTTP and routing components must not perform business database operations directly.
- Database infrastructure must not depend on controllers or templates.
- The browser must never be trusted as the authority for permissions or protected state changes.
- Server actions must be explicitly registered and authorized.
- Component rendering must escape untrusted output by default.
- AI tools and other privileged integrations must use explicit permissions and validated schemas.
- Avoid circular dependencies and global mutable state.

## Request lifecycle

### Initial page request — target flow

1. Web server forwards the request to Nora.
2. Application bootstrap loads configuration and services.
3. Router selects the route.
4. Middleware processes request policies.
5. The controller or page handler resolves the application operation.
6. Components and templates render HTML on the server.
7. Nora includes or references its official browser runtime.
8. The response is sent to the browser.

### Reactive interaction — target flow

1. The browser runtime receives a declared event.
2. It determines whether the event is local or requires a server action.
3. For server actions, it submits an action identifier and minimal validated payload.
4. Nora validates the request, CSRF protections, component ownership, authorization, and input schema.
5. The action runs in PHP.
6. Nora computes the response or targeted rendered update.
7. The browser runtime applies the update while preserving relevant DOM state.
8. Errors are returned safely and can be presented without exposing internal details.

These are target flows. Update the diagrams and descriptions as implementation details become concrete.

## Architecture records

Significant decisions should be written as ADRs, especially decisions about component state, request transport, DOM patching, hydration avoidance, local-vs-server events, and error recovery.

## Current status

The PHP foundation includes HTTP, routing, middleware, dependency injection, configuration, database-related classes, security primitives, validation, templates, and CLI code. The full reactive UI architecture remains a design and implementation milestone; inspect `IMPLEMENTATION_STATUS.md` before depending on individual features.