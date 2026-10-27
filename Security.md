# Security

Security is a core architectural requirement. A reactive UI runtime increases the importance of explicit action boundaries because browser events may invoke server-side PHP.

## Security principles

- Treat every browser request and payload as untrusted.
- Authorize every protected server action on every request.
- Validate action identifiers and arguments against explicit schemas.
- Register allowed actions; never dispatch arbitrary PHP methods based on client input.
- Enforce CSRF protections where applicable.
- Escape untrusted output in the correct HTML context.
- Use parameterized database queries.
- Apply access checks to component data, nested components, and retrieved records.
- Do not expose secrets, raw PHP errors, internal file paths, or unrestricted serialized objects.
- Keep logs useful while redacting credentials, tokens, passwords, and sensitive request data.

## Reactive-action threat model

The target runtime should explicitly defend against:

- Forged or guessed action identifiers.
- Cross-site request forgery.
- Cross-site scripting.
- Mass assignment and writable-state abuse.
- Unauthorized reads and mutations.
- Replayed or duplicated operations where those operations are not idempotent.
- Stale component state and forged component identifiers.
- Unsafe HTML insertion.
- Overly large payloads and denial-of-service patterns.
- Session confusion or cross-user component state leakage.

## Server-authoritative state

Client-side state can be useful for presentation, but it is not proof of authorization or data integrity. Re-check permissions and business constraints on the server before a protected operation.

## Reporting vulnerabilities

Before public release, the maintainer should configure an appropriate private vulnerability reporting channel in GitHub and verify access and response procedures. Do not publish exploit details in a public issue before coordinating a responsible disclosure.

## Status

Security classes and tests exist in the current foundation, according to the project implementation report. This document describes requirements for the future reactive action runtime as well. It is not a certification or guarantee that Nora has been independently security-audited.