# Getting Started

This guide helps you verify the current Nora foundation on a local machine. The exact APIs may evolve while the reactive UI engine is being designed.

## Requirements

- PHP 8.2 or later, subject to the version currently declared in `composer.json`.
- Composer.
- Git is recommended for development.
- MySQL/MariaDB is needed only for database integration checks that use a live database.

## Install the current repository

From the Nora repository root:

```powershell
composer install
composer validate --strict
composer test -- --display-warnings
composer audit
```

A skipped database integration test does not count as a passing database integration test. Follow the output to identify any missing environment configuration.

## Inspect CLI commands

```powershell
php .\bin\nora --help
php .\bin\nora --version
```

Use the help output as the source of truth for the current commands. Do not assume a planned command exists if the CLI does not list or implement it.

## Create a sample application

Run this from a safe parent directory, not over your framework checkout:

```powershell
$nora = "C:\path\to\Nora"
Set-Location $env:TEMP
php "$nora\bin\nora" new nora-smoke-test
Set-Location "$env:TEMP\nora-smoke-test"
composer install
```

Replace `C:\path\to\Nora` with the absolute path to your Nora repository.

## Run the development server

Use the CLI usage currently displayed by `php bin/nora --help`. The verified local workflow used:

```powershell
php "$nora\bin\nora" serve 127.0.0.1 8080
```

Keep the server terminal open. In a second terminal, request the local URL:

```powershell
curl.exe -i http://127.0.0.1:8080/
```

A successful smoke test should return the expected status and expected body. A `200 OK` alone is not enough if the body is incorrect.

## Current limitations

This guide describes the current PHP foundation. It does not imply that Nora's planned reactive component model, no-island runtime, DOM patching, or browser-side state synchronization is already available. Those capabilities are tracked in [Reactive UI](Reactive-UI) and the [Roadmap](Roadmap).