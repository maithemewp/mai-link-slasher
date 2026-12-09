# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

0.1.1 is released (PUC 6.0, Requires PHP 8.1). `develop` carries the fleet "current and consistent" pass: PHPStan at level 5 (clean, empty baseline), `config.platform.php` pinned to `Requires PHP` 8.1, the fleet exclusion list in `.distignore` and `.gitattributes`, the shared PHPStan workflow, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-link-slasher` prints only the plugin name.
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-link-slasher check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.

## Gotchas

- The whole plugin is `mai-link-slasher.php`. No test suite and no npm build.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
