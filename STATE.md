# State
Updated: December 8, 2026 by Claude

## Now
- 2.0.1 is released (PUC 6.0, December 7, 2026). 2.0.0, the namespaced rework with PHP 8.3 as the floor, shipped October 22, 2026. Its history and decisions are in `TODO.md` and `CHANGES.md`.
- December 8, 2026, fleet "current and consistent" pass on develop (plan `~/Plugins/.agents/2026-12-07-fleet-current-plan.md`):
  - @wordpress/scripts 30 to 37, rebuilt. Built JS is byte-identical. The form CSS lost its `-moz-column-count` prefix, and the `.asset.php` files are pretty-printed.
  - giggsey/libphonenumber-for-php 9.0.45, giggsey/locale 2.10.0, symfony/polyfill-mbstring 1.44.1.
  - `config.platform.php` is 8.3 in `composer.json` and `tests/composer.json`, matching Requires PHP.
  - PHPStan moved from `tests/` to the root: `phpstan.neon.dist`, `phpstan-baseline.neon` (70 errors, the same count as before), level 6, szepeviktor/phpstan-wordpress plus WP-CLI and ACF Pro stubs, all in the root `require-dev`. `.github/workflows/phpstan.yml` from the guard template.
  - Fleet `.distignore` and `.gitattributes`.
- December 8, 2026, WordPress 7.2 is out. The suite now runs on it: roots/wordpress-no-content 7.2 in `tests/composer.lock` (wp-phpunit stays 7.1.5, the newest published). Two tests expected `wp_kses_post()` to keep the text inside a `<script>` element. WordPress 7.2's new HTML API kses drops it, so they now expect the safer output. No shipped code changed.

## Next
- Release the fleet pass changes when Mike says (patch release).
- `TODO.md` still reads as the pre-2.0.0 rework log. Its "Resume here" section is out of date.

## Blocked / waiting on
- Nothing.

## Verify
- PHP tests in a throwaway copy, so the committed `vendor/` stays prod-only: `composer test-setup`, then `composer test`. 709 tests passed on WordPress 7.2 on December 8, 2026, on PHP 8.3 and 8.4. Database `mai_locations_tests`, MySQL root at 127.0.0.1. ACF Pro loads from `~/Plugins/mai-engine/vendor/wpengine/advanced-custom-fields-pro` unless `MAI_LOCATIONS_ACF_DIR` is set.
- Static analysis, also in a throwaway copy: `composer install`, then `composer stan`.
- `npm ci && npm run build`, then `git diff --stat -- build`.
- Editor check on a local Mai Engine test site: every block inserts, saves and reloads with no invalid-block warning.

## Gotchas
- The filter and address search blocks only go inside the filters block (`parent` in their `block.json`), so inserting them at the top level does nothing.
- Two tests follow kses, which keeps the text inside a removed `<script>` before WordPress 7.2 and drops it from 7.2. Their expectations check the version, so the suite passes on 7.1 and 7.2.
- php-stubs/wordpress-stubs has no 7.2 release yet (newest v7.1.2). Move it and regenerate the baseline when it ships.
- `vendor/composer/installed.php` is gitignored on purpose. It changes with every commit.
- Every public name another site may call is pinned by `tests/integration/PublicApi/PublicNamesTest.php`. Drop one only as a changelogged decision.
- The ACF table block logs a React `validateDOMNesting` whitespace warning in the editor console. It comes from ACF's block preview, not from this plugin's build.
