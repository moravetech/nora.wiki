# Security

Security is a core engineering concern for Nora. The framework includes several security building blocks, but it has not yet been independently certified or comprehensively reviewed for production use.

## Current reported security components

The latest implementation report lists:

- Password hashing support.
- Session management and session middleware.
- Authentication interfaces and session authentication.
- Authorization gates and authorization exceptions.
- CSRF token management and CSRF middleware.
- Validation components.
- Centralized exception handling and structured logging components.

These components must be evaluated in context. Their presence alone does not establish that an application is secure.

## Application security practices

When building an application with Nora:

- Keep secrets out of source control and public directories.
- Use least-privilege database credentials.
- Use parameterized SQL queries; validate identifiers separately.
- Validate input and escape output at the correct context-specific boundary.
- Enforce authorization for every protected operation and resource.
- Use HTTPS in production and secure cookie settings appropriate to the deployment.
- Apply CSRF protection to applicable browser-based state-changing requests.
- Rate-limit sensitive endpoints such as authentication routes.
- Validate file uploads and prevent path traversal.
- Avoid executing untrusted input as PHP, shell commands, or SQL.
- Avoid logging passwords, tokens, session identifiers, API keys, or sensitive request bodies.
- Keep dependencies updated and review security advisories.

## Reporting a vulnerability

Until a dedicated security contact is published, do not post exploitable vulnerabilities or secret values in public issues. Contact the maintainers through the private security-reporting channel listed in the official repository, if available. If no private channel exists, ask the maintainers to establish one before disclosing sensitive details.

Include affected version or commit, impact, reproduction steps, and a proposed mitigation where possible. Do not include real credentials or data belonging to other users.

## Verification status

The project report states that the available automated tests passed and `composer audit` reported no known advisories at that time. This is not equivalent to a security audit. Real MySQL/MariaDB integration, hosted CI, production deployment, and broader production threat testing remain unverified or incomplete.

Before production use, conduct a focused security review, test session and CSRF behavior in realistic scenarios, review authorization boundaries, and document supported configurations and limitations.