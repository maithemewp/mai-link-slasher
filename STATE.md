# State
Updated: 2026-12-31 by Claude (Opus 5.6)

## Now

0.1.3 is released. It adds the shared PHP guard (`php-guard.php`), which turns the plugin off with a notice on PHP older than 8.1. PHPStan runs at level 5 with an empty baseline.

## Next

Nothing planned.

## Blocked / waiting on

Nothing.

## Verify

- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- The whole plugin is `mai-link-slasher.php`. No test suite and no npm build.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
