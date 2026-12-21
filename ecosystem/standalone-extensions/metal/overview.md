# Overview

![CI](https://github.com/php-io-extensions/metal/actions/workflows/ci.yml)

[![CI](https://img.shields.io/github/actions/workflow/status/php-io-extensions/metal/ci.yml?style=flat-square&label=CI)](https://github.com/php-io-extensions/metal/actions/workflows/ci.yml)
[![Metal API](https://img.shields.io/badge/Metal_API-11.2%25_%28194%2F1738%29-blue?style=flat-square)](https://github.com/php-io-extensions/metal/blob/v0.12.0/SUPPORT.md)

1:1 PHP bindings of Metal, `CAMetalLayer` and `CAEDRMetadata`, as classes named after their native counterparts. Version 0.12.0. macOS only.

A handle is one PHP object per native object, retained while PHP holds it. It depends on no other extension: a `CGSize` is `[width, height]`, a `CGColorSpaceRef` is its address, and an `NSError` is `['domain', 'code', 'localizedDescription']`. An `NSException` becomes `MetalException`.

## Requirements

- macOS with Metal
- 64-bit PHP 8.4 or later, NTS or ZTS

## Install

After the Homebrew bottles are published, choose the formula for your PHP version and thread mode. For example, on Apple silicon with Sequoia or Tahoe, use one of these for PHP 8.4.

```bash
brew install php-io-extensions/tap/php8.4-metal      # NTS
brew install php-io-extensions/tap/php8.4-zts-metal  # ZTS
```

Through PIE:

```bash
pie install php-io-extensions/metal
```

From a checkout of this repository:

```bash
./install-macos.sh
```

That builds into Homebrew `php@8.4` and `php@8.4-zts`, ad-hoc signs the `.so`, and writes `30-metal.ini`. Pass other PHP binaries as arguments to install those instead.

## Names

- One PHP class per Metal type, one method per selector. Keywords are joined in camelCase: `newLibraryWithSource:options:error:` is `newLibraryWithSourceOptionsError()`.
- Flag parameters take `Enum|int`. Enum cases are the C constant without its type prefix, in upper snake case: `MTLPixelFormatRGBA8Unorm` is `MTLPixelFormat::RGBA8_UNORM`.
- A descriptor's `[[X alloc] init]` is `X::new()`. A class factory keeps the selector name (`MTLVertexDescriptor::vertexDescriptor()`, `CAMetalLayer::layer()`). Properties are `name()` / `setName()`; a renamed getter keeps its name (`isBlendingEnabled()`).
- `pointer(): int` and `static fromPointer(int $pointer): ?static` hand an object to another extension. The address is trusted to hold the called class's object. `0` is `null`.
- An `NSError**` is a by-reference `?array &$error` in native position, filled with `['domain', 'code', 'localizedDescription']`, or `null` when Metal reports none. `MTLCommandBuffer::error()` returns the same array, or `null`.
- A `CGSize` is `[width, height]`; any other array throws `ValueError`.
- A `CGColorSpaceRef` is its address, `0` for none, as another extension's `pointer()` gives it (ext-appkit's `CGColorSpace::pointer()`). An address holding another CF type throws `TypeError`; any other address is trusted. `colorspace()` does not retain: its address is good while the layer keeps that colour space.
- A `string|int` byte argument is a PHP string or an address. `0` is refused. Any other address is trusted. A string shorter than the call's byte count throws `ValueError`. Other integers reach Metal as they are; see [errors](/docs/{{version}}/ecosystem/standalone-extensions/metal/architecture/errors) for the refusals a probe keeps.

## Coverage

[SUPPORT.md](https://github.com/php-io-extensions/metal/blob/v0.12.0/SUPPORT.md) lists every method and property accessor that the SDK's Metal headers
declare on a class, category or protocol, QuartzCore's Metal classes (`CAMetalLayer`,
`CAMetalDrawable`, `CAEDRMetadata`, `CAMetalDisplayLink`) and Metal's C functions, not deprecated or
unavailable on macOS, each marked bound or not; the API badge is computed from it. Regenerate both
after a binding change, and check them:

```bash
php84 scripts/support.php           # writes SUPPORT.md and the badge
php84 scripts/support.php --check   # exits 1 when either is stale
```

## Example

Clear a 2×2 texture to green and read one pixel back:

```php
$texture = MTLTextureDescriptor::texture2DDescriptorWithPixelFormatWidthHeightMipmapped(
    MTLPixelFormat::RGBA8_UNORM, 2, 2, false
);
$texture->setStorageMode(MTLStorageMode::SHARED);
$texture->setUsage(MTLTextureUsage::RENDER_TARGET);
$texture = MTLCreateSystemDefaultDevice()->newTextureWithDescriptor($texture);

$pass = MTLRenderPassDescriptor::renderPassDescriptor();
$color = $pass->colorAttachments()->objectAtIndexedSubscript(0);
$color->setTexture($texture);
$color->setLoadAction(MTLLoadAction::CLEAR);
$color->setClearColor(new MTLClearColor(0.0, 1.0, 0.0, 1.0));
$color->setStoreAction(MTLStoreAction::STORE);

$commands = MTLCreateSystemDefaultDevice()->newCommandQueue()->commandBuffer();
$commands->renderCommandEncoderWithDescriptor($pass)->endEncoding();
$commands->commit();
$commands->waitUntilCompleted();

$pixel = MTLCreateSystemDefaultDevice()->newBufferWithLengthOptions(4, MTLResourceOptions::STORAGE_MODE_SHARED);
$texture->getBytesBytesPerRowFromRegionMipmapLevel(
    $pixel->contents(), 4, new MTLRegion(new MTLOrigin(1, 1, 0), new MTLSize(1, 1, 1)), 0
);
// the 4 bytes at $pixel->contents() are 00 ff 00 ff
```

## Testing

```bash
php84 "$(command -v composer)" install
php84 -d memory_limit=128M vendor/bin/pest
zhp -d memory_limit=128M vendor/bin/pest
```

`php84` is Homebrew `php@8.4`. `zhp` is `php@8.4-zts`. Pest 5 requires ext-appkit 0.12.x and ext-posi for the integration tests. Install both for each PHP before running Composer. The tap does this automatically from `require-dev`. Metal itself loads without either extension. On runners without a Metal device, GPU tests skip. Layer integration runs offscreen without a window or presentation deadlines. The default suite excludes crash probes. Run those explicitly with `vendor/bin/pest tests/Probes` on a separate `--enable-metal-probes` build.
