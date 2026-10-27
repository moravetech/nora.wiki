# Development and Testing

This page documents the current reported verification workflow. Always check the repository's scripts and CI configuration for the exact commands supported by your checkout.

## Quality checks

```bash
composer validate --strict
composer test -- --display-warnings
composer audit
```

The reported implementation also underwent PHP syntax checks across 50 files. Use the exact syntax-check command documented by the repository if you need to repeat that check.

## Latest reported results

According to the project's latest report:

- 61 tests and 190 assertions passed.
- 50 PHP files passed syntax checks.
- `composer validate --strict` passed.
- `composer audit` reported no known advisories.
- A generated application returned HTTP `200` with `Hello from Nora`.
- One MySQL integration test was skipped because `NORA_TEST_DSN` was not configured.

These are point-in-time results from the report, not a guarantee that all future commits pass.

## Testing principles

- Test observable behavior, not only class existence.
- Cover normal flows, edge cases, failures, and security boundaries.
- Preserve existing tests when refactoring.
- Use deterministic doubles for external services where practical.
- Run integration tests against real supported infrastructure when available.
- Distinguish passed, failed, skipped, and blocked tests in all reports.
- Never claim a test passed if it was not actually executed.

## Database integration

Use a dedicated test database configured through the project's documented `NORA_TEST_DSN` setting. Do not point integration tests at production data. A skipped integration test should be reported as unverified, not passed.

## CI

A CI workflow file exists in the repository, but hosted CI execution was not confirmed in the latest report. Check the workflow configuration and latest GitHub Actions run before claiming that hosted CI is green.

## Pull request checklist

Before submitting a pull request:

- Explain the problem and intended change.
- Add or update tests.
- Run relevant quality checks.
- Update documentation and diagrams where needed.
- Note breaking changes and migration needs.
- Avoid committing secrets, generated artifacts, or unrelated formatting changes.
- Report commands and outcomes accurately.