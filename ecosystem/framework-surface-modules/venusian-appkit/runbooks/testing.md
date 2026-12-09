# Testing

Pest suite against the real toolkit, in a workbench of path repositories; macOS only.

## Suites

`phpunit.xml` has two suites:

* **Windowless** (`tests/Windowless`: `MenuBarTest`, `VideoManagerTest`) puts nothing on screen: the application is never activated and no window is presented.
* **Integration** (`tests/Integration`) drives the real toolkit, and windows appear on screen. It covers the registration (the provider builds no driver until `toolkits.default` selects it), the session and window lifecycle, resize mail, alerts and the save panel as sheets, every primitive's native state and mail, layout settings (margins, flow, label truncation, button padding, style and icon size, dropdown icons), slider dragging, scroll-view watching, the web view and video.

One driver per process, because there is one application per process. `tests/Pest.php` boots a `RenderedInstance` with a config repository (`toolkits.default` set to `appkit`), Topside's `TopsideServiceProvider` and `VenusianAppkitServiceProvider`, and shares it across tests. Helpers: `driver()`, `session()`, `openWindow()`, `closeAll()`, `takeMail()` (empties the session's outbox), and `pumpFor($seconds)` and `pumpUntil($condition, $seconds)`, both through the real sleeper (`ToolkitPump::sleep`, which sends the latest mail per pump as the loop does).

## Video

`tests/Integration/VideoTest.php` uses `tests/fixtures/clip.mp4` (1.2 s, 160 × 120 H.264) and `tone.m4a` (1 s AAC), played from disk and from PHP's built-in server with byte ranges (`fixtures/serve.php`). One case makes a volume of its own with `hdiutil` and detaches it after. Every video case runs once for each driver (`webview` and `avkit`) and reads the player's own state: the element through WebKit, or the `AVPlayer`. `VideoManagerTest` checks the manager, including the avkit driver being refused in a PHP whose autoloader has no jovian/venusian-avkit.

The workbench needs a path repository for `jovian/venusian-avkit`, and ext-avkit loaded, because `require-dev` has the package.

## Rules for writing tests

* Every Integration test closes all windows before and after it: an open window's events end a budgeted wait early.
* Wait on conditions (`pumpUntil`) with generous limits, never a fixed pump, for activation and playback. Under machine load a fixed 0.3 s missed key status.
* Presenting a window posts `WindowFocused`; drain it before asserting on later mail.
* macOS activation is cooperative: when another app holds focus, a test that needs the window active is skipped.

## Workbench

Never the repo root.

1. Copy the package (no vendor) to a scratch directory.
2. Add path repositories, symlinked: `<framework>/src/Voyager/*` and `<surface>/src/Surface/*`, and one for `jovian/venusian-avkit`.
3. `composer install`, then `php84 vendor/bin/pest` and `zhp vendor/bin/pest`.

Delete the workbench after.

## CI

`.github/workflows/tests.yml` runs on `macos-15` for PHP 8.4 and 8.5, each on NTS and ZTS (a cell refuses a PHP of the other thread safety). It builds ext-appkit and ext-avkit from their `0.11.x` branches (installing appkit's headers before avkit compiles), clones `venusian/topside` from `0.11.x` as a path repository, runs `composer update --prefer-stable`, and runs `vendor/bin/pest`.
