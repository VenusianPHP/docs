# Changelog

What changed in this package, newest first.

### 2026-12-21

* **Version**: 0.12.0 in `PHP_AVKIT_VERSION` (`php_avkit.h`); `branch-alias` `dev-main` is `0.12.x-dev`. 93 / 2658 (3.5%). Depends on no other extension. Shipped in tag v0.12.0 (`7c4be03`).
* **CI**: `macos-15` and `macos-26` × PHP `8.4`, `8.5`, `8.6` × `nts`, `zts`, with the tap's PHP and test dependencies installed per series and thread mode. The test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`, with `ext-appkit` `^0.12.0` as a dev requirement). The load step checks that avkit loads without appkit and reads the fixture with avkit alone. 0.12.0 uses standard C `offsetof` for PHP 8.6. The video output test copies a paused item's first frame, and the audio engine test wires and detaches a player node without playback. `tests/SupportTest.php` compares the README badge with `SUPPORT.md`. [build](/docs/{{version}}/ecosystem/standalone-extensions/avkit/runbooks/build-install-test)
* **Publishing**: a new `.github/workflows/brew.yml` asks `php-io-extensions/homebrew-tap` to build and publish each pushed `v*` tag. The README adds the Homebrew install (`brew install php-io-extensions/tap/php8.4-avkit`, `php8.4-zts-avkit` for ZTS).

### 2026-12-14

* **Probes**: `tests/Probes/CompletionHandlerTest.php`, the ZTS-only probes for `AVAudioPlayerNode` buffer completion handlers, is removed.

### 2026-12-13

* **No extension dependency**: avkit no longer requires ext-appkit or compiles against its headers. `composer.json` `require` is `php` `>=8.4`; `ZEND_MOD_REQUIRED("appkit")`, the `config.m4` lookup of appkit's headers and `PHP_ADD_EXTENSION_DEP([avkit], [appkit])` are gone, and `install-macos.sh` no longer stops when appkit is not loaded. avkit has its own object model (`src/runtime.m`), boxing by class chain; every handle class is a root or extends an avkit class, and `AVPlayerView` no longer extends appkit's `NSView`. `config.m4` adds `src/runtime.m` and links CoreFoundation. [on appkit](/docs/{{version}}/ecosystem/standalone-extensions/avkit/architecture/on-appkit)
* **Address hand-off**: every handle class has `pointer()` and `fromPointer()`; another extension takes an avkit object by address, as `NSView::fromPointer($playerView->pointer())` puts an `AVPlayerView` into an ext-appkit view hierarchy. [bindings](/docs/{{version}}/ecosystem/standalone-extensions/avkit/api/bindings)
* **Values**: an `NSURL` is a URL string (a `ValueError` for one `URLWithString:` cannot read), an `NSError` / `NSError**` is `['domain', 'code', 'localizedDescription']` (`?array &$error`), `naturalSize` is `[width, height]`, and `AVPlayerView::initWithFrame()` takes `[x, y, width, height]`. An `NSException` is `AVKitException` instead of appkit's `AppKitException`. `AVPlayerView` keeps no main-thread gate. [errors](/docs/{{version}}/ecosystem/standalone-extensions/avkit/architecture/errors), [decode path](/docs/{{version}}/ecosystem/standalone-extensions/avkit/architecture/decode-path)

### 2026-11-28

* **Version**: 0.11.4 in `PHP_AVKIT_VERSION` (`php_avkit.h`). 93 / 2658 (3.5%). Requires ext-appkit 0.11.3. Shipped in tag v0.11.4 (`0f307bc`).
* **Fix**: `config.m4` compiles into PHP beside appkit: it found appkit's header only in an installed PHP's include directory, empty in a php-src tree, so `--enable-appkit --enable-avkit` stopped at configure. It takes php-src's `ext/appkit` when there, and declares `PHP_ADD_EXTENSION_DEP([avkit], [appkit])`. Checked: php-src 8.4.28 compiled with both in, and the phpize install and suite on Homebrew 8.4 NTS and ZTS (40 passed, 2 skipped). [on appkit](/docs/{{version}}/ecosystem/standalone-extensions/avkit/architecture/on-appkit)
* Requires ext-appkit 0.11.3: `ext-appkit` is `^0.11.3` in composer.json, the README and the build runbook. [build](/docs/{{version}}/ecosystem/standalone-extensions/avkit/runbooks/build-install-test)
* **Version**: 0.11.3 in `PHP_AVKIT_VERSION` (`php_avkit.h`). 93 / 2658 (3.5%). Still requires ext-appkit 0.11.2. Shipped in tag v0.11.3 (`ae83976`).

### 2026-11-27

* `AVPlayer` `seekToTime:toleranceBefore:toleranceAfter:` (`seekToTimeToleranceBeforeToleranceAfter()`). `seekToTime:` may land on a nearby key frame; two zero `CMTime` tolerances seek to the time itself. `AVPlayerItemFailedToPlayToEndTimeNotification` and `AVPlayerItemFailedToPlayToEndTimeErrorKey`. [bindings](/docs/{{version}}/ecosystem/standalone-extensions/avkit/api/bindings)

### 2026-11-12

* Item video output and audio engine: `AVPlayerItemOutput`, `AVPlayerItemVideoOutput`, `AVPlayerItem` outputs, `AVPlayer` volume; `AVAudioEngine`, nodes, `AVAudioFormat`, `AVAudioPCMBuffer`, `AVAudioTime` from `stubs/AVFAudio.stub.php`. `AVAudioPlayerNode` `scheduleBuffer…` is not bound yet (it waits on a typemap entry for `AVAudioNodeCompletionHandler`). [bindings](/docs/{{version}}/ecosystem/standalone-extensions/avkit/api/bindings)

### 2026-11-11

* Bundle created with ext-avkit 0.11.2: AVFoundation, AVKit, CoreMedia and CoreVideo 1:1 on ext-appkit's object model, compiled against appkit's installed `php_appkit_api.h`. [on appkit](/docs/{{version}}/ecosystem/standalone-extensions/avkit/architecture/on-appkit)
* Playback classes moved from ext-appkit: `AVPlayerItem`, `AVPlayer`, `AVPlayerView` (an appkit `NSView`), their enums, `AVPlayerItemDidPlayToEndTimeNotification`, and `CMTime`. appkit's `CMTime::make()`, `makeWithSeconds()`, `getSeconds()` and `FLAG_*` are now `CMTimeMake()`, `CMTimeMakeWithSeconds()`, `CMTimeGetSeconds()` and `kCMTimeFlags_*`.
* Decode path, the same job as ext-ffmpeg's: `AVURLAsset` → `AVAssetReader` → `AVAssetReaderTrackOutput` → `CMSampleBuffer` → `CVPixelBuffer` (BGRA, by address) or `CMBlockBuffer` (PCM bytes). The test clip decodes to 10 frames of 64×48 and 44100 samples of 16-bit mono PCM. Suite 25 passed (311 assertions) on Homebrew PHP 8.4 NTS and ZTS. [decode path](/docs/{{version}}/ecosystem/standalone-extensions/avkit/architecture/decode-path), [bindings](/docs/{{version}}/ecosystem/standalone-extensions/avkit/api/bindings), [errors](/docs/{{version}}/ecosystem/standalone-extensions/avkit/architecture/errors), [build](/docs/{{version}}/ecosystem/standalone-extensions/avkit/runbooks/build-install-test)
