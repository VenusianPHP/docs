# Overview

AppKit toolkit driver for Venusian Topside (the Surface toolkit layer): connects PHP to `NSApplication`, opens its windows, builds their menu bars and turns Topside's views into AppKit controls through ext-appkit.

## Requirements

- macOS (AppKit through ext-appkit).
- PHP `~8.4.27||^8.5.12`, ext-appkit ^0.11.3.
- `venusian-surface/toolkits` and `venusian-surface/contracts` ^0.11, `venusian-voyager/nuts-and-bolts` ^0.11.
- For video: `venusian-surface/toolkits` and `venusian-surface/contracts` 0.11.4 or later (Topside 0.11.3 has no concrete `TKVideo`).
- Suggested: `jovian/venusian-avkit` (with ext-avkit) for the `avkit` video driver.

## Install

```
composer require jovian/venusian-appkit
```

The latest tag is v0.11.3.

## How it plugs in

The package sits on the Surface toolkit layer (`venusian-surface/toolkits`). Its provider, `VenusianAppkitServiceProvider` (a `ToolkitAdapterServiceProvider`), is discovered through `extra.venusian.providers`. It registers the toolkit under the name `appkit`, merges the package's `config/appkit.php` as `appkit`, and builds no driver until `toolkits.default` (or a request for `appkit` by name) asks for one. Building the driver starts nothing native: there is no session until the driver connects.

```php
// the config repository: toolkits.default
'toolkits' => ['default' => 'appkit'],
```

The driver, `AppkitAdapterDriver`, refuses to build off macOS (`Appkit driver requires macOS`) and without ext-appkit (`ext-appkit missing. Install it with 'pie install php-io-extensions/appkit'`). It names the three things Topside's toolkit layer asks a toolkit for:

| Piece | Class | What it is |
|---|---|---|
| Session | `AppkitSession` (on `Appkit`) | `NSApplication` launched once, Dock presence while connected, the event pump and a wake from the event loop. See [Session](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/session). |
| Window | `AppkitWindow` | An `NSWindow` wired to Topside's window lifecycle, with alerts and save panels as sheets. See [Windows and menus](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/windows-and-menus). |
| Menu bar | `AppkitMenuBar` | One `NSMenu` per window, and one for no key window. Same page. |
| Primitives | `UI/Appkit*` | One AppKit class for each of Topside's `TK*` views and containers. See [Primitives](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/primitives). |
| Video | `AppkitVideoManager` and its drivers | The players behind `AppkitVideo`. See [Video](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/video). |

## What it provides

The driver maps these Topside classes to AppKit ones, so a view written once with Topside shows as real AppKit controls:

* Containers: column, row, fixed, flow, grid, overlay, scroll view, tab view, split view.
* Text and buttons: label, button, toggle button, link, check box, switch (`TKToggle`), text input (plain, secret and search), text area.
* Choices and values: dropdown, combo box, date picker, segmented control, slider, progress bar, spinner, separator.
* Collections: table, list view, collection view, tree.
* Media and web: image, web view, video.

There is no canvas primitive: the map has no `TKCanvas`, so nothing in v0.11.3 shows a framebuffer or lends the view's layer to a rendering engine.

## Config

`config/appkit.php` is merged into the config repository as `appkit`:

```php
return [
    'backend' => [
        'stage' => [
            'color_space' => AppkitColorSpace::SRGB,
        ],
    ],

    'video' => [
        'driver' => env('APPKIT_VIDEO_DRIVER', 'webview'),
    ],
];
```

* `appkit.video.driver` (env `APPKIT_VIDEO_DRIVER`, default `webview`) picks the player behind video views. See [Video](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/video).
* `appkit.backend.stage.color_space` is in the published defaults, with an `AppkitColorSpace` enum of the `kCGColorSpace*` names, but nothing in v0.11.3's `src/` reads it.

## Video

`AppkitVideo` (Topside's `TKVideo`) plays a file or an https URL through the driver named in `appkit.video.driver`:

* `webview`: shows the media as a `WKWebView`'s document.
* `avkit`: an `AVPlayer` in an `AVPlayerView`, through `jovian/venusian-avkit` (a suggestion, checked when the driver is made).

Another package or the app adds a driver with `AppkitAdapterDriver::video()->extend()`.

```php
$video = $window->column('root')->video('player')->fill(true, true);
$video->setSource('/Users/me/Movies/clip.mp4');
$video->play();
```

## Input

Input comes from AppKit's own controls: each control posts Topside's mail when the user acts on it, and posts nothing for a change made from code. The menu bar sets the key equivalents, and the package keeps a bare key (one with no Primary, Ctrl or Alt) for the control that has focus. See [Input](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/input).

## What v0.11.3 does not have

v0.11.2 moved the package off the Surface bridge. `AppkitBridgeDriver`, `AppkitCanvas`, `AppkitStagedWindow`, the HumanInput `appkit` engine and the `gamecontroller` pad source, right-click mail and context menus, and canvas pointer mail are not in `src/`, and the package no longer requires `venusian-surface/bridge`, `windows` or `human-input`. The package's window notes also list focus tracking, window and button-role keys, right clicks and the clipboard compare on key as not yet ported from the bridge-era window.
