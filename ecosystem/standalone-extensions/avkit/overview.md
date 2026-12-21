# Overview

[![CI](https://img.shields.io/github/actions/workflow/status/php-io-extensions/avkit/ci.yml?style=flat-square&label=CI)](https://github.com/php-io-extensions/avkit/actions/workflows/ci.yml)
[![AVFoundation API](https://img.shields.io/badge/AVFoundation_API-3.5%25_%2893%2F2658%29-blue?style=flat-square)](https://github.com/php-io-extensions/avkit/blob/v0.12.0/SUPPORT.md)

1:1 PHP bindings of AVFoundation, AVFAudio, AVKit, CoreMedia and CoreVideo, as classes and functions named after their native counterparts. Version 0.12.0. macOS only.

A handle is one PHP object per native object, retained while PHP holds it. avkit depends on no other extension: an `NSURL` is a URL string, an `NSError` is `['domain', 'code', 'localizedDescription']`, a `CGSize` is `[width, height]` and an `NSRect` is `[x, y, width, height]`. Another extension takes an avkit object by its address: `NSView::fromPointer($playerView->pointer())` puts an `AVPlayerView` into an ext-appkit view hierarchy. An `NSException` becomes `AVKitException`.

## Requirements

- macOS
- PHP 8.4, NTS or ZTS

## Install

On Apple silicon, choose the Homebrew formula for your PHP version and thread mode. For example, with PHP 8.4 NTS run

```bash
brew install php-io-extensions/tap/php8.4-avkit
```

For ZTS use `php8.4-zts-avkit`. macOS supplies all the native frameworks. The [Homebrew tap](https://github.com/php-io-extensions/homebrew-tap) also provides the `mackit` set with AppKit, AVKit, Metal, posi and SPIRV-Cross.

Through PIE:

```bash
pie install php-io-extensions/avkit
```

From a checkout of this repository:

```bash
./install-macos.sh
```

That builds into Homebrew `php@8.4` and `php@8.4-zts`, ad-hoc signs the `.so`, and writes `30-avkit.ini`. Pass other PHP binaries as arguments to install those instead.

## Names

- One PHP class per native class or CF type, one method per selector. Keywords are joined in camelCase: `assetReaderTrackOutputWithTrack:outputSettings:` is `assetReaderTrackOutputWithTrackOutputSettings()`.
- A C function is a global function under its C name: `CMTimeMake()`, `CMSampleBufferGetImageBuffer()`, `CVPixelBufferGetBytesPerRow()`.
- Enum cases are the C constant without its type prefix, in upper snake case: `AVAssetReaderStatusCompleted` is `AVAssetReaderStatus::COMPLETED`.
- An `NSDictionary` argument (asset options, reader output settings) is a PHP array with string keys and string, int, float, bool or avkit object values.
- An `NSURL` argument is a URL string (`file:///path/movie.mp4`); one `URLWithString:` cannot read is a `ValueError`.
- An `NSError**` is a by-reference `?array &$error` in native position, set to `['domain', 'code', 'localizedDescription']` or `null`.
- Every handle has `pointer()`, its address, and `fromPointer()`, the avkit object at an address another extension answered.
- A pixel address is an `int` (`CVPixelBufferGetBaseAddress()`), valid while the buffer is locked. `CMBlockBufferCopyDataBytes()` writes the bytes into its by-reference string when it returns 0.

## What is bound

| Framework | Bound |
|---|---|
| AVFoundation | `AVAsset` (duration, tracks, tracksWithMediaType:), `AVURLAsset` (URLAssetWithURL:options:, URL), `AVAssetTrack` (trackID, mediaType, naturalSize, nominalFrameRate, timeRange, formatDescriptions), `AVAssetReader` (assetReaderWithAsset:error:, asset, status, error, timeRange (+set), canAddOutput:, addOutput:, startReading, cancelReading), `AVAssetReaderOutput` (mediaType, alwaysCopiesSampleData (+set), copyNextSampleBuffer), `AVAssetReaderTrackOutput` (assetReaderTrackOutputWithTrack:outputSettings:, track), `AVPlayerItem` (playerItemWithURL:, status, duration, error, outputs, addOutput:, removeOutput:), `AVPlayer` (playerWithPlayerItem:, play, pause, rate (+set), currentTime, seekToTime:, seekToTime:toleranceBefore:toleranceAfter:, isMuted (+set), volume (+set), timeControlStatus, actionAtItemEnd (+set), currentItem, replaceCurrentItemWithPlayerItem:), `AVPlayerItemOutput`, `AVPlayerItemVideoOutput`. Enums `AVAssetReaderStatus`, `AVPlayerItemStatus`, `AVPlayerTimeControlStatus`, `AVPlayerActionAtItemEnd`. Constants `AVMediaTypeVideo`, `AVMediaTypeAudio`, `AVPlayerItemDidPlayToEndTimeNotification`, `AVPlayerItemFailedToPlayToEndTimeNotification`, `AVPlayerItemFailedToPlayToEndTimeErrorKey`, `AVFormatIDKey`, `AVSampleRateKey`, `AVNumberOfChannelsKey`, `AVLinearPCMBitDepthKey`, `AVLinearPCMIsFloatKey`, `AVLinearPCMIsBigEndianKey`, `AVLinearPCMIsNonInterleaved`, `kAudioFormatLinearPCM` |
| AVFAudio | `AVAudioEngine` (attach/detach, connect, startAndReturnError, mainMixerNode, outputNode, isRunning), `AVAudioNode` / `AVAudioIONode` / `AVAudioOutputNode`, `AVAudioMixerNode`, `AVAudioPlayerNode` (play, pause, stop, playerTimeForNodeTime:), `AVAudioFormat`, `AVAudioBuffer` / `AVAudioPCMBuffer` (channel data as addresses), `AVAudioTime`, enum `AVAudioCommonFormat`, `AVAudioPlayerNodeBuffer*` options, `kAudioFormatFlag*`. `scheduleBuffer…` is not bound yet |
| AVKit | `AVPlayerView` (initWithFrame:, player (+set), controlsStyle (+set)), enum `AVPlayerViewControlsStyle`, `AVKitException` |
| CoreMedia | `CMTime`, `CMTimeRange`, `CMVideoDimensions`, `AudioStreamBasicDescription` value classes; `CMSampleBuffer`, `CMBlockBuffer`, `CMFormatDescription`, `CMVideoFormatDescription`, `CMAudioFormatDescription`; `CMTimeMake`, `CMTimeMakeWithSeconds`, `CMTimeGetSeconds`, `CMTimeCompare`, `CMTimeRangeMake`, `CMTimeRangeGetEnd`, `CMSampleBufferGetImageBuffer`, `CMSampleBufferGetDataBuffer`, `CMSampleBufferGetFormatDescription`, `CMSampleBufferGetPresentationTimeStamp`, `CMSampleBufferGetDuration`, `CMSampleBufferGetNumSamples`, `CMBlockBufferGetDataLength`, `CMBlockBufferCopyDataBytes`, `CMFormatDescriptionGetMediaType`, `CMVideoFormatDescriptionGetDimensions`, `CMAudioFormatDescriptionGetStreamBasicDescription`; `kCMTimeFlags_*`, `kCMMediaType_Video`, `kCMMediaType_Audio` |
| CoreVideo | `CVBuffer`, `CVImageBuffer`, `CVPixelBuffer`; `CVPixelBufferLockBaseAddress`, `CVPixelBufferUnlockBaseAddress`, `CVPixelBufferGetBaseAddress`, `CVPixelBufferGetBytesPerRow`, `CVPixelBufferGetWidth`, `CVPixelBufferGetHeight`, `CVPixelBufferGetPixelFormatType`, `CVPixelBufferGetDataSize`, `CVPixelBufferIsPlanar`, `CVPixelBufferGetPlaneCount` and the `…OfPlane` getters; `kCVPixelBufferLock_ReadOnly`, `kCVPixelFormatType_32BGRA`, `kCVPixelBufferPixelFormatTypeKey` |

## Coverage

[SUPPORT.md](https://github.com/php-io-extensions/avkit/blob/v0.12.0/SUPPORT.md) lists every method and property accessor that the SDK's AVFoundation,
AVFAudio, AVKit, CoreMedia and CoreVideo headers declare on a class or category, and their `AV`, `CM` and
`CV` C functions, not deprecated or unavailable on macOS, each marked bound or not; protocol
methods (delegates) are not counted. The API badge is computed from it. Regenerate both after a
binding change, and check them:

```bash
php84 scripts/support.php           # writes SUPPORT.md and the badge
php84 scripts/support.php --check   # exits 1 when either is stale
```

## Example

Every frame of a movie as BGRA pixels, every audio chunk as 16-bit PCM:

```php
$asset = AVURLAsset::URLAssetWithURLOptions('file:///Users/me/movie.mp4', null);
$reader = AVAssetReader::assetReaderWithAssetError($asset, $error) ?? throw new RuntimeException($error['localizedDescription']);
$video = AVAssetReaderTrackOutput::assetReaderTrackOutputWithTrackOutputSettings(
    $asset->tracksWithMediaType(AVMediaTypeVideo)[0],
    [kCVPixelBufferPixelFormatTypeKey => kCVPixelFormatType_32BGRA],
);
$audio = AVAssetReaderTrackOutput::assetReaderTrackOutputWithTrackOutputSettings(
    $asset->tracksWithMediaType(AVMediaTypeAudio)[0],
    [AVFormatIDKey => kAudioFormatLinearPCM, AVLinearPCMBitDepthKey => 16, AVLinearPCMIsFloatKey => false,
        AVLinearPCMIsBigEndianKey => false, AVLinearPCMIsNonInterleaved => false],
);
$reader->addOutput($video);
$reader->addOutput($audio);
$reader->startReading();

// One reader feeds both outputs: read them in turn so neither backs up behind the other.
do {
    if (! is_null($frame = $video->copyNextSampleBuffer())) {
        $pixels = CMSampleBufferGetImageBuffer($frame);
        CVPixelBufferLockBaseAddress($pixels, kCVPixelBufferLock_ReadOnly);
        $address = CVPixelBufferGetBaseAddress($pixels);   // BGRA, CVPixelBufferGetBytesPerRow() bytes a row
        CVPixelBufferUnlockBaseAddress($pixels, kCVPixelBufferLock_ReadOnly);
    }
    if (! is_null($chunk = $audio->copyNextSampleBuffer())) {
        $block = CMSampleBufferGetDataBuffer($chunk);
        CMBlockBufferCopyDataBytes($block, 0, CMBlockBufferGetDataLength($block), $pcm);
    }
} while (! is_null($frame) || ! is_null($chunk));
```

## Test

The Pest 5 suite uses ext-appkit ^0.12.0 for the run loop, views and notifications. Only the tests require it.

```bash
composer install
php84 -d memory_limit=128M vendor/bin/pest
zhp -d memory_limit=128M vendor/bin/pest
```

## License

MIT. See [LICENSE](https://github.com/php-io-extensions/avkit/blob/main/LICENSE).
