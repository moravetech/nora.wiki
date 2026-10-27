# Reactive UI Vision

## Goal

Nora aims to be a **PHP-first reactive full-stack framework** with a developer experience comparable in spirit to component-based UI frameworks, without requiring ordinary developers to create a separate JavaScript application or manually manage interactive UI islands.

This is the project's defining direction. It must be delivered through working code, documented APIs, and browser-level tests—not just branding.

## Intended developer experience

The intended workflow is:

1. Define a component and its state using Nora's PHP component API.
2. Render useful HTML on the server for the initial page.
3. Let Nora's official browser runtime initialize automatically.
4. Bind supported UI events declaratively.
5. Validate and authorize server actions.
6. Update the relevant DOM when state changes, without a full-page reload for ordinary interactions.
7. Coordinate nested components and shared state through a coherent runtime.

The developer should not have to manually mount a collection of separate islands or write custom JavaScript for common interactions.

## Important technical distinction

PHP does not execute in the browser. Nora will therefore need a first-party browser runtime, likely written in JavaScript or TypeScript and shipped as part of Nora. The goal is to remove the need for application developers to write or manage that runtime—not to claim that no browser-side code exists.

## Local interactions vs. server actions

Some interactions can be handled locally by Nora's runtime, for example:

- Opening a dialog.
- Switching tabs.
- Showing or hiding a UI section.
- Local presentation state.

Operations that require trusted business logic should be handled by the server, for example:

- Persisting data.
- Permission checks.
- Protected mutations.
- Authoritative validation.
- Database operations.

The runtime must not treat client-provided state as authoritative merely because it was previously rendered by the server.

## Proposed API example — not yet a public API

The following is an illustration of the experience Nora may provide. It is **not** a promise that these classes, attributes, or methods exist in the current implementation.

```php
final class Counter
{
    public int $count = 0;

    public function increment(): void
    {
        $this->count++;
    }
}
```

A future template syntax might bind a button to `increment` and render the current count. The final syntax must be chosen only after the component lifecycle, action validation, state ownership, and rendering model have been designed and tested.

## Required architecture

The reactive engine must define:

- Component identity and lifecycle.
- Props, state, computed values, and state ownership.
- Initial server-side rendering.
- Automatic runtime loading.
- Explicit server-action registration.
- Request transport and response format.
- State serialization and validation.
- Targeted DOM updates and reconciliation.
- Input focus, selection, scroll, and keyed-list preservation.
- Nested component coordination.
- Loading, error, retry, and connection recovery behavior.
- CSRF protection and authorization.
- Browser compatibility and accessibility.
- Debugging and performance instrumentation.

## Minimum vertical-slice acceptance criteria

The first real reactive prototype is successful only when:

1. A PHP component renders to HTML.
2. The generated page loads Nora's runtime automatically.
3. A UI event invokes an explicitly registered PHP action.
4. The server validates the request and action arguments.
5. The PHP state changes and the relevant output updates.
6. The update happens without a full-page reload.
7. No custom application JavaScript or manual island configuration is required.
8. Forged or unauthorized actions are rejected.
9. Focus and relevant form state are preserved during updates.
10. Unit, integration, and browser tests verify the end-to-end lifecycle.

## Current status

The reactive UI engine and no-island experience are the product direction to implement. Do not assume they are available in the current framework until the repository's implementation status and runnable examples confirm them.