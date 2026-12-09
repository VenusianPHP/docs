# Video

How `AppkitVideo` (Topside's `TKVideo`) plays a file or an https URL through a video manager and the driver named in `appkit.video.driver`.

## What the author gets

A video view takes a source that is an absolute file path, a `file://` URL or an `https://` URL, and plays it in the view with the calls and mail `TKVideo` already defines. The app picks the player with one config value, `webview` (the default) or `avkit`.

Video needs Topside 0.11.4 or later (`venusian-surface/toolkits` and `venusian-surface/contracts` ^0.11.4). Topside 0.11.3 has no concrete `TKVideo` and no `Video*` mail, so the example below does not run on it.

```php
$video = $window->column('root')->video('player')->fill(true, true);
$video->setMuted(true)->setLoop(true);
$video->setSource('/Users/me/Movies/clip.mp4');
$video->play();
$video->seek(0.5);
```

`pause()`, `setControls()`, `position()`, `duration()` and `isPlaying()` work the same way. The view posts `VideoPlaying`, `VideoPaused`, `VideoEnded` and `VideoFailed`.

```php
// config/appkit.php (an entry in the file's returned array)
'video' => [
    'driver' => env('APPKIT_VIDEO_DRIVER', 'webview'),
],
```

A driver name the manager does not know throws the manager's own "Driver [x] not supported." A driver that cannot run (its extension or package is missing) throws when it is made, with the install line, the way `AppkitAdapterDriver` does for ext-appkit.

## Manager and drivers

`AppkitAdapterDriver::video()` builds the package's video manager once, the first time a video asks. `AppkitWindow::adapter()` gives a window its driver, and `AppkitVideo` asks its window, so there is no global lookup.

| Piece | File | What it is |
|---|---|---|
| `AppkitVideo` | `src/UI/AppkitVideo.php` | The one `TKVideo` of this package. It owns no player code: every `apply*` and `read*` hook forwards to the player its driver made, and it is the player's listener. |
| `AppkitVideoManager` | `src/Video/AppkitVideoManager.php` | Extends the framework's `Manager`. `getDefaultDriver()` reads `appkit.video.driver`; `createWebviewDriver()` and `createAvkitDriver()` make the built-in drivers. |
| `AppkitVideoDriver` | `src/Video/AppkitVideoDriver.php` | Interface. `player(AppkitVideoListener $listener): AppkitVideoPlayer` makes one player for one view. A driver checks what it needs in its constructor. |
| `AppkitVideoPlayer` | `src/Video/AppkitVideoPlayer.php` | Interface, one per view: `view(): NSView`, `load(?string $url, bool $muted, bool $loop, bool $controls)`, `play()`, `pause()`, `seek(float)`, `setMuted(bool)`, `setLoop(bool)`, `setControls(bool)`, `position(): float`, `duration(): ?float` and `release()`. |
| `AppkitVideoListener` | `src/Video/AppkitVideoListener.php` | Interface the player reports to: `videoPlaying()`, `videoPaused()`, `videoEnded()` and `videoFailed(?string $reason)`. `AppkitVideo` turns them into Topside's video mail. |
| `WebViewVideoDriver`, `WebViewVideoPlayer` | `src/Video/WebView/` | The `webview` driver. Nothing outside this folder knows about a web view. |
| `AvkitVideoDriver`, `AvkitVideoPlayer` | `src/Video/Avkit/` | The `avkit` driver. Nothing outside this folder knows about jovian/venusian-avkit. |

Another package or the app adds a driver with `extend()` on the manager:

```php
$driver->video()->extend('elsewhere', fn () => new MyVideoDriver());
```

A player gives an `NSView` and takes a URL; how it shows the media is its own business.

A video that takes no input shows no controls: the player is given controls only while both `setControls(true)` and the [enabled cascade](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/primitives#enabled-state) allow them. `hasControls()` keeps what was set.

## The webview driver

`webview` makes one `WKWebView` per player. The media is the page: WebKit shows a media file as a document that holds one `<video>` element (audio files too).

| Source | Call |
|---|---|
| `https://`, `http://` | `loadRequest:` with the URL |
| `file://` or a file path | `loadFileURL:allowingReadAccessToURL:`, read access to the file alone |
| null | An empty page |

The media is the page, not an HTML page holding a `<video>`, because WebKit lets a page read a local file only through `loadFileURL:allowingReadAccessToURL:` (an HTML string reads nothing), and a `file://` page shows a `file://` resource only on its own volume. With the media as the page both rules hold on every volume.

The driver needs `WKWebView`, `WKWebViewConfiguration`, `WKUserContentController`, `WKUserScript` and `WKScriptMessage`, which ext-appkit 0.11.2 and later has. It throws with the install line when one is missing.

### Script and reports

* A document-start user script takes the `<video>` WebKit makes (found twice on a media document, taken once): autoplay off, paused, and the muting, looping and controls of the load, the picture whole on black.
* A document-end script reports a page with no element (a 404 page, a file that is not media) as an error.
* Reports come through one `WKScriptMessageHandler` as JSON with the load's number. A report from an earlier load is dropped.
* Calls wait until the element is taken, then run through `evaluateJavaScript:` with no completion handler. A `play()` rejected with `AbortError` (a pause interrupted it) is not a failure.
* A `pause` before `ended` at the end (the position at the duration) is dropped.

### Failures

| What happens | Result |
|---|---|
| The source is not a URL WebKit can read | `VideoFailed` with `WebKit cannot read '<source>' as a URL.` |
| The server cannot be reached, or the file is not there | `VideoFailed` with the error's localized description |
| The document ends with no `<video>` element | `VideoFailed` |
| The media cannot be decoded | `VideoFailed` with the element's message |
| `WebKitErrorDomain` 204, "Plug-in handled load" | Not a failure: WebKit ends every media document's navigation with it |
| `NSURLErrorCancelled` | Not a failure: another load replaced this one |

### Release

`release()` removes the message handler and the scripts, clears the delegate, stops the load and loads an empty page, so a removed view posts nothing.

## The avkit driver

`avkit` wraps jovian/venusian-avkit's `AvkitPlayer` (an `AVPlayer` in an `AVPlayerView`) and is its listener, passing each report on. `load()` hands over muting, looping and controls, then the URL. Seeks are exact (ext-avkit `seekToTime:toleranceBefore:toleranceAfter:`).

The package is a `suggest`. `AvkitVideoDriver` checks when it is made and throws with the install line for either one that is missing:

* `The 'avkit' video driver needs ext-avkit. Install it with 'pie install php-io-extensions/avkit'`
* `The 'avkit' video driver needs jovian/venusian-avkit. Install it with 'composer require jovian/venusian-avkit'`
