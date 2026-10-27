# Getting Started

This page describes how to begin working with the Nora repository. Nora is still in early development, so commands and APIs may evolve. Check the repository's current `README.md` and `composer.json` before relying on any command in a particular checkout.

## Requirements

- PHP 8.2 or newer, subject to the version declared by the current repository.
- Composer.
- Git.
- PHP extensions required by the project's Composer configuration.
- A MySQL/MariaDB test database only when running the database integration test suite.

## Get the source

Use the official Nora repository URL published by Morave Technologies. The canonical repository URL was not specified in this wiki draft, so do not copy a guessed URL from this page.

```bash
git clone <OFFICIAL_NORA_REPOSITORY_URL>
cd <NORA_REPOSITORY_DIRECTORY>
composer install
```

Replace the placeholders with the real repository URL and directory name.

## Run the checks

```bash
composer validate --strict
composer test -- --display-warnings
```

The available scripts depend on the checked-out version. If a command is not defined, inspect the `scripts` section in `composer.json` and follow the repository's `README.md`.

## Try the example application

The current project report says that Nora's CLI was used to scaffold and serve a generated application, and the application returned HTTP `200` with `Hello from Nora`.

Use the current CLI help output and repository documentation to determine the exact supported scaffold and serve commands. Do not assume that every command mentioned in a roadmap is implemented in every revision.

## Database integration tests

The MySQL integration test requires a separately configured test database and the `NORA_TEST_DSN` environment variable. Configure it only with a dedicated disposable test database, never a production database. Use test-only credentials and follow the current repository's environment-variable documentation.

If the DSN is missing, the integration test may be skipped. A skipped test is not evidence that the integration passed.

## Troubleshooting

- **Composer validation fails:** check `composer.json`, lockfile consistency, and the installed Composer version.
- **PHP extension missing:** compare the error with the required extensions in Composer configuration.
- **Database integration skipped:** configure the documented test DSN and ensure the test database is reachable.
- **CLI command differs:** inspect the current `bin/nora` implementation and its help output.

For bugs, include your PHP version, operating system, steps to reproduce, expected behavior, actual behavior, and relevant test output. Remove secrets and personal data before sharing logs.