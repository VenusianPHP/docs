# InstallSdkCommand and ToolCommands

`install:sdk` requires venusian/build globally under the one PHP binary; `bin/venusian` adds the commands every installed venusian-tool package declares.

## install:sdk

`#[AsCommand(name: 'install:sdk')]`, registered in `bin/venusian`.[^command][^binary-test]

| Piece | Value |
|-------|-------|
| Runs | `[...Host::phpCommand(composer), 'global', 'require', 'venusian/build:^0.11', '--no-interaction']` through `ProcessRunner`; `composer` found by `Host::find()`, so it runs under the PHP binary running the installer[^command][^command-test] |
| Package | `BuildPackage::COMPOSER` = `venusian/build:^0.11`[^build] |
| Exit 0 | composer succeeded; prints "Run `venusian build` inside a Venusian app"[^command-test] |
| Exit 1 | composer missing (named; nothing runs), or composer failed (its output repeated)[^command-test] |

## Tool discovery

`ToolCommands::fromInstalled()` asks `Composer\InstalledVersions::getInstalledPackagesByType(BuildPackage::TOOL_TYPE)` (`venusian-tool`), reads each package's `composer.json` at its install path, and returns the class names under `extra.venusian.commands` in package order; non-list or non-string entries are skipped. Both lookups are closures a test can replace.[^tools][^tools-test] `bin/venusian` adds each returned class after `install:sdk` when it exists and extends Symfony's `Command`.[^bin][^binary-test]

A package is a tool by `"type": "venusian-tool"` plus that `extra` block. venusian/build declares `Venusian\Build\Console\BuildCommand`, which is how `venusian build` appears after `install:sdk`.

[^command]: InstallSdkCommand
[^tools]: ToolCommands
[^build]: BuildPackage
[^bin]: discovery loop
[^command-test]: Pest coverage for execute()
[^tools-test]: Pest coverage for ToolCommands
[^binary-test]: Pest coverage for registration and discovery in bin/venusian
