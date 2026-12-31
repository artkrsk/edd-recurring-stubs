# EDD Recurring stubs

Auto-generated PHPStan / IDE stubs for [EDD Recurring](https://easydigitaldownloads.com/downloads/recurring-payments/).
Self-contained (safe to `require_once`), so PHPStan can resolve `EDD_Subscription`,
`EDD_Subscriptions_DB`, and the rest of the EDD Recurring type surface without the plugin installed.

## Usage with PHPStan

Install the package, which brings the other stubs with it:

```bash
composer require --dev arts/edd-recurring-stubs
```

Add to your `phpstan.neon`:

```neon
parameters:
    scanFiles:
        - vendor/php-stubs/wordpress-stubs/wordpress-stubs.php
        - vendor/arts/easy-digital-downloads-stubs/easy-digital-downloads-stubs.php
        - vendor/arts/edd-recurring-stubs/edd-recurring-stubs.php
```

Use `scanFiles`, not `bootstrapFiles`: PHPStan runs bootstrap files as PHP, and the EDD Recurring stubs call WordPress functions and extend EDD classes that would have to be loaded first.

Then run PHPStan with a rule level and more memory than PHP's default 128 MB:

```bash
vendor/bin/phpstan analyse src --level=5 --memory-limit=1G
```

## Regenerating

Point `.env` at an EDD Recurring checkout (see `.env.example`), then:

```bash
composer install
composer generate
```

The generator scans the plugin source with `php-stubs/generator`, strips stray code, neutralizes
`abstract` methods, injects the `EDD_RECURRING_*` constants, and appends empty stubs for any
referenced-but-missing parent type so the output loads cleanly on its own.
