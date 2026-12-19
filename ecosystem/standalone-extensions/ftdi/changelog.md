# Changelog

What changed in this package, newest first.

### 2026-12-18

* **Version**: 0.12.0 in `composer.json` and `PHP_FTDI_VERSION` (`php_ftdi.h`); `branch-alias` `dev-main` is `0.12.x-dev`. Shipped in tag v0.12.0 (`2a83296`).
* **Native memory in data transfers**: `ftdi_write_data()` and `ftdi_write_data_submit()` take an int `$data` as the address of native memory; `ftdi_read_data()` and `ftdi_read_data_submit()` gain `int $buf = 0`, and with an address `ftdi_read_data()` answers libftdi's count or negative code. A transfer frees only a buffer it made. String calls are unchanged. Addresses are trusted, except that 0 is refused for a write. [async](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/async-transfers-and-the-libusb-pump), [functions](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/functions)
* **0.11.1**: `composer.json` and `PHP_FTDI_VERSION` were set to 0.11.1 with the address calls, so a package can require them; 0.11.1 was never tagged.
* **32-bit PHP**: `ftdi_read_data_set_chunksize`, `ftdi_write_data_set_chunksize` and the `index` of `ftdi_usb_open_desc_index` refused every value on `armhf`, because their upper bound was `(zend_long) UINT_MAX`, which is -1 where `zend_long` is 32 bits. The bound is `ZEND_LONG_MAX` there now; an address or chip ID with bit 31 set is a negative int. [functions](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/functions)
* **CI**: builds and tests PHP `8.6` beside `8.4` and `8.5` (`ubuntu-24.04` and `macos-15` × `nts`, `zts`); the test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`), since Pest v4 does not install on PHP 8.6. `offsetof` replaces `XtOffsetOf`, which PHP 8.6 removed.
* **Publishing**: new `.github/workflows/apt.yml` and `.github/workflows/brew.yml` ask `php-io-extensions/apt` and `php-io-extensions/homebrew-tap` to build and publish each pushed `v*` tag.
* **Coverage**: `scripts/support.php` and `SUPPORT.md` record that 66 of `ftdi.h`'s 70 functions are bound; `ftdi_readstream` is recorded as not bound.

### 2026-10-28

* **Version**: 0.11.0 in `composer.json` and `PHP_FTDI_VERSION` (`php_ftdi.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change. 12 passed on Homebrew PHP 8.4 NTS and ZTS and the Pi on 8.4 ZTS.
* **Open — x86_64 box**: not built on the x86_64 Ubuntu-family 8.4 NTS box; it lacks `pkg-config libftdi1-dev`.

### 2026-10-12

* **Version**: 0.10.5 in `composer.json` and `PHP_FTDI_VERSION`. No API change. Steps past 0.10.1 through 0.10.4 to line up with the sibling extensions.
* **README**: rewritten on the php-io-extensions template (header badges, two-part basic usage, requirements table, PIE / install script / phpize install paths, API, OKF section, suite run). Suite count (12 passed, 85 assertions) run against a scratch build on Homebrew PHP 8.4 NTS, libftdi1 1.5.

### 2026-10-09

* `extra.venusian.system` in composer.json: the apt packages `venusian build` installs to compile the extension, the run-time packages a `.deb` carrying it depends on or recommends beyond what `dpkg-shlibdeps` sees, and the Homebrew packages for a dev install.

### 2026-10-04

* **Creation**: Bundle created for ext-ftdi 0.10.0, the plain-C rewrite: [module](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/guide/module), [libftdi 1.5 guards](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/guide/libftdi-15-guards), [objects](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/objects), [functions](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/functions), [async](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/async-transfers-and-the-libusb-pump), [EEPROM](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/eeprom), [constants](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/constants), [build](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/runbooks/build-install-test), [upgrade from 0.9](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/reference/upgrade-from-09).
* **Update**: libftdi1 floor raised to 1.5 in `config.m4` and both installers; 1.4 lacks bound functions and constants. [module](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/guide/module)
