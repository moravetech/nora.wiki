# Testing and Quality

## Local checks

From the repository root, run:

```powershell
composer install
composer validate --strict
composer test -- --display-warnings
composer audit
```

For syntax checks on Windows PowerShell:

```powershell
$files = Get-ChildItem -Path src,tests,bin -Recurse -File -Filter *.php
$failed = $false

foreach ($file in $files) {
    php -l $file.FullName
    if ($LASTEXITCODE -ne 0) {
        $failed = $true
    }
}

if ($failed) {
    throw "PHP syntax errors found."
}

"All discovered PHP files passed syntax checks."
```

Inspect every skipped test. A skipped integration test is not a passed integration test.

## Database integration

The current MySQL integration test expects `NORA_TEST_DSN` to be configured for a dedicated MySQL/MariaDB test database. Inspect `tests/Integration/DatabaseServerTest.php` to confirm any additional variables and setup steps.

Never point integration tests at production data. Use a test database with disposable data and a least-privilege account.

## Application smoke test

Create an application with the current CLI in a separate temporary directory, install its dependencies, start the development server, and verify both HTTP status and response body using a local request.

A status of `200 OK` is insufficient if the body or behavior is incorrect.

## Reactive UI test strategy — required for the target engine

The reactive runtime needs more than PHP unit tests. Add:

- Unit tests for component state and lifecycle.
- Integration tests for action registration and dispatch.
- Security tests for forged actions, CSRF, authorization, and schema validation.
- Browser end-to-end tests that click controls and assert targeted DOM changes.
- Tests confirming interactions do not trigger full-page reloads where they should not.
- Tests for focus, selection, keyed lists, nested components, and shared state.
- Tests for network failures, timeouts, retries, and malformed responses.
- Accessibility checks for common interactive controls.
- Performance tests for payload size, event latency, and DOM update cost.

## Reporting

Record exact commands and actual test results. Distinguish PASS, FAIL, SKIPPED, BLOCKED, and NOT IMPLEMENTED. Do not describe hosted CI as passing unless an actual GitHub Actions run has succeeded.