# Changelog

What changed in this package, newest first.

### 2026-12-18

* **Version**: 0.12.0 in `PHP_KQUEUE_VERSION` (`php_kqueue.h`); `branch-alias` `dev-main` is `0.12.x-dev`. No API or behaviour change. CI adds PHP `8.6` (`macos-15` × PHP `8.4`, `8.5`, `8.6` × `nts`, `zts`), and the test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`). A new `.github/workflows/brew.yml` asks `php-io-extensions/homebrew-tap` to build and publish each pushed `v*` tag. Shipped in tag v0.12.0 (`f759452`).

### 2026-10-28

* **Version**: 0.11.0 in `PHP_KQUEUE_VERSION` (`php_kqueue.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change; built and loaded on Homebrew PHP 8.4 NTS and ZTS.

### 2026-10-11

* **Creation**: Bundle created for ext-kqueue 0.10.5 from the repository history (ef7d2cc through f8f99a8): [module](/docs/{{version}}/ecosystem/standalone-extensions/kqueue/guide/module), [functions](/docs/{{version}}/ecosystem/standalone-extensions/kqueue/api/functions), [structs](/docs/{{version}}/ecosystem/standalone-extensions/kqueue/api/structs), [constants](/docs/{{version}}/ecosystem/standalone-extensions/kqueue/api/constants), [build](/docs/{{version}}/ecosystem/standalone-extensions/kqueue/runbooks/build-install-test).
