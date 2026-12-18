# Changelog

What changed in this package, newest first.

### 2026-12-18

* **Version**: 0.12.1 in `PHP_EPOLL_VERSION` (`php_epoll.h`). No API or behaviour change. The argument range tests now check what each integer width does: on 64-bit PHP a value outside the C type throws `ValueError`; on 32-bit PHP every integer fits, so the value reaches the kernel and its answer comes back. The suite passes on 32-bit ARM (`armhf`). A new `.github/workflows/apt.yml` asks `php-io-extensions/apt` to build and publish each pushed `v*` tag. Shipped in tag v0.12.1 (`7a93f9e`).

### 2026-12-17

* **Version**: 0.12.0 in `PHP_EPOLL_VERSION` (`php_epoll.h`); `branch-alias` `dev-main` is `0.12.x-dev`. No API or behaviour change. CI adds PHP `8.6` (`ubuntu-24.04` × PHP `8.4`, `8.5`, `8.6` × `nts`, `zts`), and the test suite moves from Pest v4 to Pest v5. The README example now runs as written, using `cat` subprocesses. `install-debian-trixie.sh` reads the CLI scan dir from `PHP_CONFIG_FILE_SCAN_DIR` instead of parsing `php --ini` output. Shipped in tag v0.12.0 (`1e250db`).

### 2026-10-28

* **Version**: 0.11.0 in `PHP_EPOLL_VERSION` (`php_epoll.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change; Linux-only, not built on macOS.

### 2026-10-11

* **0.10.6**: define `HAVE_SOCKETS` before including `ext/sockets/php_sockets.h` when the header exists. Debian-family PHP packages build ext/sockets shared and leave the macro undefined, which made the header empty and 0.10.5 fail to compile under PIE (`unknown type name 'php_socket'`, seen on an Ubuntu/Forge box). See [module](/docs/{{version}}/ecosystem/standalone-extensions/epoll/guide/module).
* **Creation**: Bundle created for ext-epoll 0.10.5 from the repository history (f7cd1e5 through 3583976): [module](/docs/{{version}}/ecosystem/standalone-extensions/epoll/guide/module), [functions](/docs/{{version}}/ecosystem/standalone-extensions/epoll/api/functions), [constants](/docs/{{version}}/ecosystem/standalone-extensions/epoll/api/constants), [build](/docs/{{version}}/ecosystem/standalone-extensions/epoll/runbooks/build-install-test).
