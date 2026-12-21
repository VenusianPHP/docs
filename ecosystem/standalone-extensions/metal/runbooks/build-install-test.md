# Build, install, test

install-macos.sh into php84 and zhp, then the Pest suite.

## Overview

`bash install-macos.sh` builds in a temp copy (the checkout stays clean) for Homebrew php@8.4 (NTS, `php84`) and php@8.4-zts (`zhp`). It installs `metal.so` into each `extension_dir`, ad-hoc signs it, and writes `30-metal.ini`. Other PHPs: pass the binaries as arguments.[^installer]

`config.m4` writes each `.m` rule itself (`-x objective-c -fno-objc-arc -fobjc-exceptions`) because `PHP_ADD_SOURCES` only knows `.c`/`.s`/`.S`/`.cpp`. It links Foundation, CoreFoundation, CoreGraphics (a `CGColorSpaceRef` address is checked by CF type ID), Metal, QuartzCore, and objc, and no other PHP extension.[^config]

```bash
php84 --ri metal && zhp --ri metal
php84 "$(command -v composer)" install
php84 -d memory_limit=128M vendor/bin/pest
zhp -d memory_limit=128M vendor/bin/pest
rm -rf vendor composer.lock .phpunit.cache
```

Both Pest 5 suites must exit 0. Load ext-posi for GPU pixel readback and ext-appkit for offscreen layer and color space tests. Both extensions are required for testing. The tap installs matching bottles from `require-dev` for each PHP. Tests needing a Metal device skip when none is available. The default suite excludes crash probes. Run `vendor/bin/pest tests/Probes` explicitly on a separate probe build.

Pushing a `v*` tag dispatches a build to `php-io-extensions/homebrew-tap` using `BREW_DISPATCH_TOKEN`. The tap builds and tests Sequoia and Tahoe bottles for PHP 8.4, 8.5 and 8.6, both NTS and ZTS.

The gate test draws a stencil-then-cover triangle into a 4× target, resolves it, blits through a buffer, and reads the pixels back.

[^installer]: install-macos.sh
[^config]: config.m4
