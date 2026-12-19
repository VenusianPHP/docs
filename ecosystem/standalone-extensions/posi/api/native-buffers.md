# Native buffers

posi_mem_alloc/free/read/write, posix_memalign, sysconf, memcpy, POSIX shared memory and mmap, the live-allocation registry, and how addresses reach ioctl() structs.

## Purpose

`ioctl()` structs such as `i2c_rdwr_ioctl_data`/`i2c_msg` and `spi_ioc_transfer` hold addresses of further buffers. PHP strings move, so they cannot be pointed at. `posi_mem_alloc()` hands out a stable address as an int; caller `pack('P', …)`s it into the struct, passes the struct through `ioctl()` bytes mode, reads results back with `posi_mem_read()`. See [descriptors](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/descriptors-and-paths).

## Functions

| Function | Does | Refuses (`ValueError`) |
|---|---|---|
| `posi_mem_alloc(int $size): int` | `ecalloc(1, size)`, records address → size | size < 1 |
| `posix_memalign(?int &$memptr, int $alignment, int $size): int` | `posix_memalign`, records address → size and marks it as the C library's; `$memptr` gets the address (0 on failure); returns 0 or the error (`EINVAL` for an alignment that is not a power of two times a pointer, `ENOMEM`), also kept for `posi_errno()`. Not zeroed, not counted in `memory_limit` | alignment or size < 1 |
| `sysconf(int $name): int` | `sysconf`; -1 for an error (errno kept) or an option with no limit. `_SC_PAGESIZE` and `_SC_PAGE_SIZE` are the page size | none |
| `posi_mem_free(int $ptr): void` | `efree`, or `free` for memory `posix_memalign` made; drops record; 0 = no-op like `free(NULL)` | unknown or already freed address; address of an `mmap()` region (release it with `munmap()`) |
| `posi_mem_write(int $ptr, string $data, int $offset = 0): void` | `memcpy` in | unknown address; range past end |
| `posi_mem_read(int $ptr, int $size, int $offset = 0): string` | `memcpy` out | unknown address; negative size; range past end |
| `memcpy(int $dest, int $src, int $n): int` | `string.h` `memcpy` from the caller's address `$src` to `$dest`, a buffer's start or an address inside it; returns `$dest`; `$n = 0` copies nothing | `$dest` in no live buffer; negative `$n`; range past end (offset = `$dest` − the buffer's start); `$src` = 0 with `$n` > 0; `$src` range sharing a byte with `$dest`'s (`$dest` = `$src` included), as C leaves an overlapping `memcpy` undefined; checked before any byte moves |
| `shm_open(string $name, int $oflag, int $mode = 0600): int` | POSIX `<sys/mman.h>` `shm_open`; returns fd or -1 with `posi_errno()` | NUL in `$name`; out-of-range int flags/mode |
| `shm_unlink(string $name): int` | POSIX `<sys/mman.h>` `shm_unlink`; returns 0 or -1 with `posi_errno()` | NUL in `$name` |
| `posix_ftruncate(int $fd, int $length): int` | POSIX `<unistd.h>` `ftruncate` (prefixed to avoid PHP's built-in stream `ftruncate()`); returns 0 or -1 with `posi_errno()` | negative `$length`; out-of-range `$fd` |
| `mmap(int $addr, int $length, int $prot, int $flags, int $fd, int $offset = 0): int\|false` | POSIX `<sys/mman.h>` `mmap`; registers mapped address in `POSI_G(allocations)` and `POSI_G(mapped)` so `posi_mem_read`/`write`/`memcpy` work on it and RSHUTDOWN unmaps any remainder; returns address or `false` with `posi_errno()` | `$length` < 1; negative `$offset` |
| `munmap(int $addr, int $length): int` | POSIX `<sys/mman.h>` `munmap`; removes from `POSI_G(mapped)` and `POSI_G(allocations)`; returns 0 or -1 with `posi_errno()` | `$length` < 1 |

Range rule: `0 ≤ offset ≤ size` and `length ≤ size − offset`, written to avoid overflow. So one past the end with a length of 0 is accepted, for `memcpy` as for `posi_mem_write`.[^posi-c]

## Registry

`POSI_G(allocations)`, HashTable keyed by address, value = size; `POSI_G(aligned)` holds the addresses of it that `posix_memalign` made, which `posi_mem_free` and request shutdown give back with `free` (the others with `efree`). `POSI_G(mapped)` holds the addresses of it that `mmap` made, which `munmap` and request shutdown give back with `munmap`; `posi_mem_free` refuses them. Every read/write/free looks the address up first, so a foreign, stale or double-freed address throws before memory is touched. `memcpy`'s `$dest` may lie inside a buffer: the exact key is tried first, then the live allocations are walked for the one whose start ≤ `$dest` ≤ its end (one past the last byte included). Request memory (`ecalloc`), so `memory_limit` counts it. RSHUTDOWN frees what is left. Per thread under ZTS.[^posi-c]

Registry guards posi's own access only, with one exception: `memcpy`'s source is the caller's, trusted, and read by posi itself without a registry check, as an address inside an `ioctl()` struct is. An address packed into an `ioctl()` struct goes to the kernel unchecked; struct layout (padding, pointer width) is caller's job. 64-bit Linux `i2c_msg` = 16 bytes: `pack('vvvxxP', addr, flags, len, ptr)`; `i2c_rdwr_ioctl_data` = `pack('PVx4', msgs, n)`. Proven on Pi 5 against ADXL343 (README example).

[^posi-c]: posi.c
