# AI Agent Integration

AI Agent support is an optional future integration direction. It must not dictate the design of the framework's mandatory runtime or add AI-provider dependencies to ordinary Nora applications.

## Possible components

- Model-provider interface and provider adapters.
- Conversation storage interfaces.
- Tool registry with explicit tool definitions.
- Input/output schema validation.
- Authorization and permission checks.
- Audit events and usage metering.
- Rate limits, timeouts, and execution limits.
- Optional retrieval and context-management interfaces.

## Tool execution safety

Never allow model output to directly become arbitrary PHP, shell commands, SQL, filesystem operations, or unrestricted network requests.

Tools should declare identifiers, input schemas, permissions, expected outputs, timeouts, and whether they mutate state. Sensitive operations must require explicit authorization.

Treat prompts, retrieved documents, tool outputs, and model responses as untrusted content. Prompt instructions are not a security boundary.

## Relationship to reactive UI

An AI assistant UI could eventually be built using Nora's reactive components, but the reactive UI engine and the agent runtime are separate concerns. The UI should use stable public component APIs; agent tools must use explicit server-side permission boundaries.

## Status

The AI Agent integration architecture is planned. Do not claim a functioning autonomous agent, live model-provider support, or production-ready tool execution until those capabilities exist and are tested.