# Shared libraries

dlopen, dlsym and dlclose as ints, the open-handle registry, and the RTLD_* constants.

## Functions

| Function | Returns |
|---|---|
| `dlopen(string $file, int $flags = RTLD_LAZY)` | handle as int, `false` when the loader cannot open the file |
| `dlsym(int $handle, string $symbol)` | symbol address as int, `0` when absent |
| `dlclose(int $handle)` | `0` on success |

Names follow `dlfcn.h`, not the `posix_` or `posi_` prefix, because the C names are the POSIX names. Constants `RTLD_LAZY`, `RTLD_NOW`, `RTLD_LOCAL`, `RTLD_GLOBAL` come from the header, so their values differ per OS. See [constants](/docs/{{version}}/ecosystem/standalone-extensions/posi/api/constants).[^posi-c]

A stale or foreign handle throws `ValueError` instead of reaching the loader. A library `dlopen()` opened twice stays loaded until `dlclose()` runs twice.

## Registry

`POSI_G(dl_handles)` maps handle address to the number of opens in this request. `dlopen()` adds or increments, `dlclose()` decrements and removes at zero. `dlsym()` and `dlclose()` throw `ValueError` for a handle not in the table. RSHUTDOWN closes each leftover handle once per open. The table is per request and per thread; the loader's own table is process-wide.[^posi-c]

## Use

The address answers "is this the same function": a caller compares `dlsym()` results from two libraries, or against an address another extension returns (for example ext-vulkan `vkGetInstanceProcAddr`), with no FFI.

```php
$libc = dlopen('/usr/lib/libSystem.B.dylib', RTLD_LAZY | RTLD_LOCAL);
$getpid = dlsym($libc, 'getpid');   // an address, > 0
dlclose($libc);
```

On Linux the C library path is `libc.so.6`.

[^posi-c]: posi.c
