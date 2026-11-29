# Enums

String- and int-backed enums for the skeleton, Topside, venusian/build, the main application's kernel, the first-party extensions, the toolkits, PIE, Packagist identity, and release-channel numbers.

## Convention

Backed PHP enums under `src/Enums/`. Cases are FULLY UPPERCASE. No class-level constants for these maps.[^enums-test]

## SkeletonPackage (`string`)

| Case | Value |
|------|-------|
| `VENUSIAN` | `venusian/venusian:^0.11.4` — the create-project token |
| `CONSOLE` | `computer` — the skeleton's console, run as `[php, 'computer', …]` |
| `ENTRY` | `main` — the skeleton's entry script, the entry-script prompt's default |
| `APPLICATION` | `MainApplication` — the skeleton's main application, the class-name prompt's default |

[^skeleton][^enums-test]

## TopsidePackage (`string`)

| Case | Value |
|------|-------|
| `COMPOSER` | `venusian/topside:^0.11` — what `composer require` takes |
| `INSTALL_COMMAND` | `install:topside` — Topside's command that sets the skeleton up for toolkit windows |

[^topside][^enums-test]

## BuildPackage (`string`)

| Case | Value |
|------|-------|
| `COMPOSER` | `venusian/build:^0.11` — what `composer global require` takes |
| `TOOL_TYPE` | `venusian-tool` — the Composer package type whose commands the installer adds |

[^build][^enums-test]

## MainKernel (`string`)

| Case | Value |
|------|-------|
| `APPLICATION_KERNEL` | `ApplicationKernel` |
| `TOOLKIT_APPLICATION` | `ToolkitApplication` — the kernel prompt's default |

What `install:topside --kernel` takes.[^kernel][^enums-test]

## FirstPartyExtension (`string`)

Value = the token `pie install` takes: Packagist package + version line.[^extension][^extension-test]

| Case | Value | `unsupportedOn($os_family)` |
|------|-------|-----------------------------|
| `EPOLL` | `php-io-extensions/epoll:^0.11` | `Linux only` unless `Linux` |
| `KQUEUE` | `php-io-extensions/kqueue:^0.11` | `macOS only` unless `Darwin` |
| `MULTICURL` | `php-io-extensions/multicurl:^0.11` | `not on Windows` on `Windows` |
| `APPKIT` | `php-io-extensions/appkit:^0.11` | `macOS only` unless `Darwin` |
| `GTK`, `QT`, `RAVEN`, `GSTREAMER` | `php-io-extensions/{name}:^0.11` | `Linux and macOS only` unless `Linux` or `Darwin` |

`extension()` = lowercase case name (each package's `php-ext.extension-name`). `core()` = `[EPOLL, KQUEUE, MULTICURL]` (`new`, `install:ext`). `toolkits()` = `[APPKIT, GTK, QT, RAVEN]` (`install:toolkit-ext`). `named($name, ?$catalog)` = case by extension name, case-insensitive, within the catalog (every case when null), or `null`. `package()` = value without the version line. `line()` = `0.11`. `developmentToken()` = `package:0.11.x-dev`. `description()` = the few words shown in the list. `companions()` = what is offered along with it: `[GSTREAMER]` for `GTK` and `RAVEN`, none for the rest; gstreamer is in neither `core()` nor `toolkits()`. `pkgConfigModules()` = the pkg-config modules a companion is offered only with: GStreamer 1.24.2 for `GSTREAMER`, `null` for the rest. The OS families follow each package's `php-ext.os-families`.

## Toolkit (`string`)

Value = the `composer require` token of the jovian adapter.[^toolkit][^extension-test]

| Case | Value | `extensionsOn('Darwin')` | `extensionsOn('Linux')` |
|------|-------|--------------------------|--------------------------|
| `APPKIT` | `jovian/venusian-appkit:^0.11` | appkit | appkit (disabled: `macOS only`) |
| `GTK` | `jovian/venusian-gtk:^0.11` | gtk, appkit | gtk |
| `QT` | `jovian/venusian-qt:^0.11` | qt | qt |
| `RAVEN` | `jovian/venusian-raven:^0.11` | raven | raven |

`key()` = lowercase name. `package()`, `extension()` (the extension its adapter is written over), `description()` and `unsupportedOn()` come from that extension. GTK needs ext-appkit on macOS because its adapter refuses to start there without it ([Topside flow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/topsideflow)).

## VideoPackage (`string`)

Value = the `composer require` token of a jovian video package.[^video][^extension-test]

| Case | Value | `extension()` | `toolkits()` |
|------|-------|---------------|--------------|
| `GSTREAMER` | `jovian/venusian-gstreamer:^0.11.0` | `GSTREAMER` | `GTK`, `RAVEN` |

`key()` = lowercase name; `package()` = value without the version line. The gtk and raven adapters suggest it for their `gstreamer` video driver.

## PiePackage (`string`)

| Case | Value |
|------|-------|
| `BINARY` | `pie` |
| `PHAR_URL` | `https://github.com/php/pie/releases/latest/download/pie.phar` |
| `INSTALL_DIRECTORY` | `.local/bin` (under the home directory) |
| `VERSION_MARKER` | `(PIE)` — text `pie --version` must print |

Used by `PieFinderNode` and `PieInstallNode` ([ExtensionsFlow](/docs/{{version}}/ecosystem/venusianphp-packages/installer/core/extensionsflow)).[^pie][^extension-test]

## InstallerPackage (`string`)

| Case | Value |
|------|-------|
| `COMPOSER` | `venusian/installer` |
| `BINARY` | `venusian` |
| `PACKAGIST_P2_URL` | `https://repo.packagist.org/p2/venusian/installer.json` |
| `USER_AGENT` | `Venusian Installer` |
| `CACHE_BODY_FILENAME` | `venusian-installer-version-check.json` |
| `CACHE_LAST_MODIFIED_FILENAME` | `venusian-installer-last-modified` |
| `NO_UPDATE_CHECK_ENV` | `VENUSIAN_INSTALLER_NO_UPDATE_CHECK` |

`USER_AGENT` is the `User-Agent` header on Packagist requests; `exposes every InstallerPackage case value` asserts every case.[^package][^enums-test]

## InstallerReleaseChannel (`int`)

| Case | Value |
|------|-------|
| `CACHE_TTL_SECONDS` | `86400` |
| `HTTP_TIMEOUT_SECONDS` | `3` |

[^channel]

[^skeleton]: SkeletonPackage
[^topside]: TopsidePackage
[^build]: BuildPackage
[^kernel]: MainKernel
[^video]: VideoPackage
[^package]: InstallerPackage
[^channel]: InstallerReleaseChannel
[^extension]: FirstPartyExtension
[^toolkit]: Toolkit
[^pie]: PiePackage
[^enums-test]: Pest coverage for the package enums
[^extension-test]: Pest coverage for FirstPartyExtension, Toolkit and PiePackage
