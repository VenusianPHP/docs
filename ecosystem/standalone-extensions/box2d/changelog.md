# Changelog

What changed in this package, newest first.

### 2026-12-20

* **Version**: 0.12.0 in `PHP_BOX2D_VERSION` (`php_box2d.h`); `branch-alias` `dev-main` is `0.12.x-dev`. Shipped in tag v0.12.0 (`e5131d3`).
* **Box2D 3.3.0**: the vendored Box2D moved from tag `v3.1.1` to upstream main `1b7aa84014e40caeb90cd80523d08f1473a2ebbc` (Box2D 3.3.0, past v3.2.0), through `4f5245d` (Scatter #1140) and then `1b7aa84` (Buoyancy #1141). Bindings, stubs, tests and README follow the new public C API 1:1: 621 functions (was 505), 90 stub classes plus `b2AssertionError` (was 72 classes), 213 constants (was 27). The mouse joint is removed; joint defs nest a `b2JointDef` `base`; motion-lock, mover and pogo joints, `b2ContactId`, recording, replay and snapshots are added; `b2Shape_ApplyBuoyancy` is added and `b2Shape_ApplyWind` does nothing when `inv_dt == 0`. `b2DynamicTree`, `b2Recording` and `b2Replay` are opaque handles. `b2World_SetPreSolveCallback()` also takes a pre-continuous callable. The PHP `b2WorldDef` drops `enqueueTask`, `finishTask` and `userTaskContext`; `b2SetAllocator`, `b2SetAssertCallback`, `b2InternalAssert` and `b2SetLogCallback` are not bound. [bindings](/docs/{{version}}/ecosystem/standalone-extensions/box2d/api/bindings)
* **Workers**: the pool is `min(workerCount, 32)` pthreads (`B2_MAX_WORKERS`), down from 64. Box2D's task callback is `void fcn(void* context)`, one task per enqueue, with no item ranges or worker index. [workers](/docs/{{version}}/ecosystem/standalone-extensions/box2d/architecture/workers-and-callbacks)
* **32-bit PHP**: on 32-bit PHP, `(zend_long) UINT32_MAX` is -1, so uint32 values were refused; a PHP int now passes as a uint32 by its bits. Packed body, shape, chain and joint ids and timer ticks return unsigned decimal strings on 32-bit PHP and ints on 64-bit PHP; the load and elapsed-time functions accept decimal strings on both. Filter masks use the PHP integer width and sign-extend into Box2D, so `-1` selects every bit. In `config.m4`, a 32-bit ARM compiler without NEON gets `BOX2D_DISABLE_SIMD`. `install-debian-trixie.sh` reads the conf.d folder from `PHP_CONFIG_FILE_SCAN_DIR`.
* **Build**: on Linux the module links libm as well as pthread.
* **CI**: `ubuntu-24.04`, `macos-15` and `macos-26` × PHP `8.4`, `8.5`, `8.6` × `nts`, `zts`. The test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`). Package verification passed on Debian trixie amd64, emulated armhf, arm64 on Jetson and Apple silicon Sequoia bottles, PHP 8.4, 8.5 and 8.6, NTS and ZTS: 103 Pest tests on 64-bit and 99 on armhf, where four integer guard cases need 64-bit PHP.
* **Publishing**: new `.github/workflows/apt.yml` and `.github/workflows/brew.yml` ask `php-io-extensions/apt` and `php-io-extensions/homebrew-tap` to build and publish each pushed `v*` tag. The README adds prebuilt package installs (`apt install php8.4-box2d`, `brew install php-io-extensions/tap/php8.4-box2d`).

### 2026-10-28

* **Version**: 0.11.0 in `PHP_BOX2D_VERSION` (`php_box2d.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change. Built and loaded on Homebrew PHP 8.4 NTS and ZTS, the Pi on 8.4 ZTS and an x86_64 8.4 NTS box: 99 passed on each.

### 2026-10-12

* **Version**: 0.10.5 in `PHP_BOX2D_VERSION`, `AGENTS.md`, `VersionTest` and this bundle. No API change. First tag; the number lines up with the sibling extensions.
* **README**: rewritten on the php-io-extensions template (header badges, two-part basic usage, requirements table, PIE / install script / phpize install paths, API, OKF section, suite run). The falling-box example and the suite count (99 passed, 1397 assertions) were run against a scratch build on Homebrew PHP 8.4 NTS.
* **install-debian-trixie.sh**: the post-install check tested `function_exists("SDL_Init")`, left over from the sdl3 installer it was copied from, so it passed only where ext-sdl3 was also installed. It now tests `extension_loaded("box2d")`.

### 2026-10-11

* Bundle created with ext-box2d 0.10.0: Box2D v3.1.1 vendored, 505 functions, 72 classes, 27 constants. Phase 9 workers verified (pool, callback queue, fork, request end); `LifecycleTest` added; `install-debian-trixie.sh` added. Suite 99 tests green on macOS NTS + ZTS and Pi 5 ZTS. [bindings](/docs/{{version}}/ecosystem/standalone-extensions/box2d/api/bindings), [guards](/docs/{{version}}/ecosystem/standalone-extensions/box2d/architecture/guards-and-errors), [workers](/docs/{{version}}/ecosystem/standalone-extensions/box2d/architecture/workers-and-callbacks), [build](/docs/{{version}}/ecosystem/standalone-extensions/box2d/runbooks/build-install-test).
