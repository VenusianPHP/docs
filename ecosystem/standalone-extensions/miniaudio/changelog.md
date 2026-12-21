# Changelog

What changed in this package, newest first.

### 2026-12-20

* **Version**: 0.12.0 in `PHP_MINIAUDIO_VERSION` (`php_miniaudio.h`) and `composer.json`; the `branch-alias` is gone. Shipped in tag v0.12.0 (`41678e0`).
* **32-bit PHP**: unsigned 32-bit limits stay wide during validation (`phpma_int` takes an `int64_t` upper bound and reports it capped at `ZEND_LONG_MAX`), live `size_t` fields use native width (`ma_context::$threadStackSize`), and `MA_UINT64_MAX` is `-1` on both PHP integer widths (`(zend_long)MA_UINT64_MAX`). [bindings](/docs/{{version}}/ecosystem/standalone-extensions/miniaudio/api/bindings)
* **Cleanup and fork**: uninitializing through the live list holds a temporary reference, because releasing a callback can drop the last reference to its own handle. After fork, interrupts and shutdown skip inherited dead queues, because the vanished threads may have held their locks. [handles](/docs/{{version}}/ecosystem/standalone-extensions/miniaudio/architecture/handles-and-ownership), [callbacks](/docs/{{version}}/ecosystem/standalone-extensions/miniaudio/architecture/callbacks)
* **CI**: `ubuntu-24.04`, `macos-15` and `macos-26` × PHP `8.4`, `8.5`, `8.6` × `nts`, `zts`. The test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`). PHP 8.6 uses standard `offsetof`. Device tests wait for the first callback instead of measuring throughput; the built-in server lifecycle test and the silence-deadline timing test are gone.
* **Publishing**: new `.github/workflows/apt.yml` and `.github/workflows/brew.yml` ask `php-io-extensions/apt` and `php-io-extensions/homebrew-tap` to build and publish each pushed `v*` tag. `composer.json` lists the APT runtime libraries `libasound2t64`, `libpulse0` and `libjack-jackd2-0 | libjack-0.125`.

### 2026-11-11

* **0.11.1**: `CoverageTest` reads the committed stubs instead of `tools/api.json`, so the suite passes on a tree without `tools/` (the published 0.11.0 tree failed CI on it). Suite 62 passed (369 assertions).
* **Pi 5**: `install-debian-trixie.sh` built and installed in 40 s on PHP 8.4.27 ZTS (aarch64); suite 62 passed (362 assertions), 3.0 s. Real hardware: a PHP data callback fed a 440 Hz tone to PulseAudio's HDMI device for 1 s (49,500 frames).

* Bundle created with ext-miniaudio 0.11.0: miniaudio 0.11.26 vendored with stb_vorbis; 924 functions (891 generated, 33 hand-written), 193 classes, 4 interfaces, 391 constants. Callback queue and every custom backend family bound. Suite 62 tests / 362 assertions green on macOS php84 NTS and ZTS. [bindings](/docs/{{version}}/ecosystem/standalone-extensions/miniaudio/api/bindings), [generator](/docs/{{version}}/ecosystem/standalone-extensions/miniaudio/architecture/generator), [handles](/docs/{{version}}/ecosystem/standalone-extensions/miniaudio/architecture/handles-and-ownership), [callbacks](/docs/{{version}}/ecosystem/standalone-extensions/miniaudio/architecture/callbacks), [build](/docs/{{version}}/ecosystem/standalone-extensions/miniaudio/runbooks/build-install-test).
* Upstream defect reproduced 1:1: `ma_audio_buffer_alloc_and_init` copies the data, then `ma_audio_buffer_init_ex` zeroes the struct including the padding over the first bytes of that data.
