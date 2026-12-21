# Bindings

Every class and function avkit binds, by framework.

## Overview

The stubs in `stubs/` are the declaration; [the overview's "What is bound" table](/docs/{{version}}/ecosystem/standalone-extensions/avkit/overview#what-is-bound) lists them by framework.

* Playback (AVFoundation, AVKit): `AVPlayerItem`, `AVPlayer`, `AVPlayerView` (a root class: `initWithFrame([x, y, width, height])`, into a view hierarchy by `pointer()`), their enums, `AVPlayerItemDidPlayToEndTimeNotification`, `AVPlayerItemFailedToPlayToEndTimeNotification` and its `userInfo` key `AVPlayerItemFailedToPlayToEndTimeErrorKey`. `seekToTime:` may land on a nearby key frame; `seekToTimeToleranceBeforeToleranceAfter()` with two zero `CMTime`s seeks to the time itself. The end of play is a notification whose object is the item: an extension that observes notifications takes the item by `pointer()`, and observes on the main queue, since AVPlayerItem may post on any thread.
* Assets and readers (AVFoundation): `AVAsset`, `AVURLAsset` (a URL string in, its `absoluteString` out), `AVAssetTrack` (`naturalSize()` as `[width, height]`), `AVAssetReader`, `AVAssetReaderOutput`, `AVAssetReaderTrackOutput`, `AVAssetReaderStatus`; media-type and output-settings constants, `kAudioFormatLinearPCM`.
* Buffers (CoreMedia, CoreVideo): `CMSampleBuffer`, `CMBlockBuffer`, `CMFormatDescription` → `CMVideoFormatDescription` / `CMAudioFormatDescription`, `CVBuffer` → `CVImageBuffer` → `CVPixelBuffer`, and their C functions under their C names.
* Item outputs (AVFoundation): `AVPlayerItemOutput`, `AVPlayerItemVideoOutput` added to an item with `addOutput()`. Ask `itemTimeForMachAbsoluteTime()` (or `itemTimeForHostTime()`) for the item time now, then `hasNewPixelBufferForItemTime()` / `copyPixelBufferForItemTimeItemTimeForDisplay()` for the `CVPixelBuffer` due; `setSuppressesPlayerRendering(true)` when PHP draws the picture. `AVPlayer::volume()` / `setVolume()`.
* Audio output (AVFAudio): `AVAudioEngine`, `AVAudioNode` → `AVAudioIONode` → `AVAudioOutputNode`, `AVAudioMixerNode`, `AVAudioPlayerNode`, `AVAudioFormat`, `AVAudioBuffer` → `AVAudioPCMBuffer`, `AVAudioTime`, `AVAudioCommonFormat`, the `AVAudioPlayerNodeBuffer*` options and the `kAudioFormatFlag*` flags. A PCM buffer's `floatChannelData()` / `int16ChannelData()` / `int32ChannelData()` are addresses, one per channel or one when interleaved. The player clock is `playerTimeForNodeTime($node->lastRenderTime())->sampleTime()`. Not bound yet: the `scheduleBuffer…` selectors, whose completion handler is the block typedef `AVAudioNodeCompletionHandler`.
* Values: `CMTime`, `CMTimeRange`, `CMVideoDimensions`, `AudioStreamBasicDescription` — `final`, public properties named as the C fields, every field a constructor argument.
* Every handle class has `pointer()` and `fromPointer()`; `AVKitException` is an `NSException` raised inside a call.

Guard notes (`bindings.json`): `CMVideoDimensions` is under `glue` (an anonymous-struct typedef the guard's index does not read), and so are `pointer` / `fromPointer` on every class and `AVKitException`; `typemap` maps `CMMediaType` and `OSType` to `int` (they resolve through `MacTypes.h`'s `FourCharCode`), `NSError`, `CGSize` and `NSRect` to `array`, and `NSURL` to `string`.
