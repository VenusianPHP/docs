# Changelog

What changed in this package, newest first.

### 2026-12-18

* **Version**: 0.12.0 in `composer.json` and `PHP_POSI_VERSION` (`php_posi.h`); `branch-alias` `dev-main` is `0.12.x-dev`. Shipped in tag v0.12.0 (`b2a56db`).
* **Shared memory and mmap**: `shm_open(string $name, int $oflag, int $mode = 0600): int`, `shm_unlink(string $name): int`, `posix_ftruncate(int $fd, int $length): int`, `mmap(int $addr, int $length, int $prot, int $flags, int $fd, int $offset = 0): int|false` and `munmap(int $addr, int $length): int`, POSIX `<sys/mman.h>`/`<unistd.h>` 1:1. `posix_ftruncate` is prefixed to avoid PHP's built-in stream `ftruncate()`. A mapping joins the native buffer registry, so `posi_mem_read`, `posi_mem_write` and `memcpy` work on it; a new table, `mapped`, marks it so `posi_mem_free` refuses it and request shutdown unmaps it with `munmap`. Constants `PROT_NONE`, `PROT_READ`, `PROT_WRITE`, `PROT_EXEC`, `MAP_SHARED`, `MAP_PRIVATE`, `MAP_ANON` (POSIX.1-2024) and `MAP_FIXED`. `config.m4` checks `sys/mman.h` and links librt where `shm_open` lives there. [native buffers](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/native-buffers), [constants](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/constants)
* **32-bit PHP**: `posix_chown`, `posix_fchown` and `posi_set_baud_rate` refused every value on `armhf`, because their upper bound was `(zend_long) UINT32_MAX`, which is -1 where `zend_long` is 32 bits. The bound is `ZEND_LONG_MAX` there now ([module](/docs/{{version}}/ecosystem/standalone-extensions/posi/guide/module)). The suite passes on 32-bit ARM and on glibc 2.42 and later: an address or handle is asserted non-zero, not positive; `TIOCGPTN` is passed as an int on either width; the `PHP_INT_MAX` range checks assert the `ValueError` on 64-bit and the call's own answer on 32-bit; `B9600` is 9600 or 015, since glibc 2.42 names a speed by its rate. The two-process shared memory test forks its child with `pcntl_fork()`; it used to start a new `php -r`, which has posi only where posi is installed, so it failed in CI, where the module is loaded with `-d extension=`.
* **CI**: builds and tests PHP `8.6` beside `8.4` and `8.5` (`ubuntu-24.04` and `macos-15` × `nts`, `zts`); the test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`), since Pest v4 does not install on PHP 8.6. A new `.github/workflows/apt.yml` asks `php-io-extensions/apt` to build and publish each pushed `v*` tag.

### 2026-12-02

* **Version**: 0.11.1 in `composer.json` and `PHP_POSI_VERSION` (`php_posi.h`). Shipped in tag v0.11.1 (`991ce83`).
* **memcpy**: `memcpy(int $dest, int $src, int $n): int`, `string.h` 1:1. `$dest` is the start of a live posi allocation or an address inside one; `$n` must fit before its end (one past the end with `$n = 0` is accepted). `$src` is the caller's address, read unchecked except that `0` is refused when `$n > 0`, and a source range that shares a byte with the destination's is refused (`ValueError` on `$src`, before any byte moves). [native buffers](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/native-buffers)

### 2026-11-08

* **Aligned memory**: `posix_memalign(?int &$memptr, int $alignment, int $size): int`, `sysconf(int $name): int`, `_SC_PAGESIZE` and `_SC_PAGE_SIZE` (`stdlib.h`, `unistd.h`). `posix_memalign` memory is in the same registry as `posi_mem_alloc`; the `posi_mem_*` functions read, write and free it, and a second table marks it as the C library's so it is freed with `free`. [native buffers](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/native-buffers), [constants](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/constants)
* **Shared libraries**: `dlopen`, `dlsym`, `dlclose` and `RTLD_LAZY`/`RTLD_NOW`/`RTLD_LOCAL`/`RTLD_GLOBAL`, `dlfcn.h` 1:1, with a handle registry. `config.m4` checks `dlfcn.h` and links libdl where `dlopen` lives there. [shared libraries](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/shared-libraries), [constants](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/constants)

### 2026-10-28

* **Version**: 0.11.0 in `composer.json` and `PHP_POSI_VERSION` (`php_posi.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change; built and loaded on Homebrew PHP 8.4 NTS and ZTS.

### 2026-10-20

* **listen**: `posix_listen` added, `listen(2)` 1:1, with `SOMAXCONN` registered if absent ([descriptors](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/descriptors-and-paths), [constants](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/constants)). SocketTest 16 passed + 1 skipped on php84, zhp and the Pi. Shipped in tag v0.10.6; `PHP_POSI_VERSION` and the composer.json `version` read 0.10.6, matching the tag.

### 2026-10-14

* **Socket descriptors**: `posix_fileno`, `posix_dup`, `posix_socket_fdopen` added for sharing one listening socket across ext-parallel threads ([descriptors](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/descriptors-and-paths)). Suite 67 passed (66 + 1 skipped on php84, which has no ext-parallel). Shipped in tag v0.10.5; `PHP_POSI_VERSION` and the composer.json `version` read 0.10.6 at that tag.

### 2026-10-11

* **README rewritten** for 0.10.5 to the php-io-extensions template: centered header with badges, problem/solution intro, two-part Basic usage sketch (ioctl on i2c-dev, with a serial-port example), per-function API in the 0.4.0 style with every hardware-free example run on php84, zhp and the Pi, requirements table, both installers, test-suite run proven from a fresh clone on php84, zhp and the Pi (55 passed, 173 assertions). No code change; `PHP_POSI_VERSION` and the composer.json `version` move to 0.10.5. Concepts untouched.

### 2026-10-04

* **Creation**: Bundle created for ext-posi 0.10.0, the plain-C rewrite: [module](/docs/{{version}}/ecosystem/standalone-extensions/posi/guide/module), [descriptors](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/descriptors-and-paths), [processes](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/processes), [termios](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/termios), [native buffers](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/native-buffers), [constants](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/constants), [build](/docs/{{version}}/ecosystem/standalone-extensions/posi/runbooks/build-install-test), [upgrade from 0.9](/docs/{{version}}/ecosystem/standalone-extensions/posi/reference/upgrade-from-09).
