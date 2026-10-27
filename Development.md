# Development

## Local environment

Nora is developed in PHP and uses Composer for dependencies. Verify supported PHP versions from the current `composer.json` and CI configuration rather than assuming every PHP release is supported.

## Common commands

```powershell
composer install
composer validate --strict
composer test -- --display-warnings
composer audit
php .\bin\nora --help
```

## Create and smoke-test an application

Run project generation from a separate temporary directory to avoid overwriting the framework repository. Follow the current CLI help text for actual command usage.

Check both HTTP status and response body when exercising the generated app.

## Code changes

- Keep changes focused and testable.
- Follow the repository's coding style.
- Add tests for changed behavior.
- Update documentation when public APIs change.
- Do not add undocumented dependencies.
- Keep the implementation status accurate.

## Reactive UI development

Changes to the future reactive engine should include server-side tests and browser-level tests. At minimum, verify that a declared interaction triggers only an allowed action, authorization is checked, the update is applied without a full page reload when intended, and browser state such as focus is preserved where relevant.