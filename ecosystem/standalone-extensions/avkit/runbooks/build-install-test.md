# Build, install, test

install-macos.sh into php84 and zhp; Pest on both; the guard's tree check.

## Steps

1. Regenerate arginfo after a stub change: `php84 /opt/homebrew/opt/php@8.4/lib/php/build/gen_stub.php stubs`.
2. `./install-macos.sh`: builds in a temporary copy for Homebrew `php@8.4` and `php@8.4-zts`, ad-hoc signs, writes `30-avkit.ini`. No other extension is needed. `AVKIT_CONFIGURE=--enable-avkit-probes` builds the probe switch.
3. With ext-appkit ^0.12.0 installed, run `composer install` for Pest 5, then `php84 -d memory_limit=128M vendor/bin/pest` and `zhp -d memory_limit=128M vendor/bin/pest`; remove `vendor/` and `composer.lock` after. The tests need ext-appkit in the same PHPs (a dev requirement): they drive the run loop and notifications through it and hand it avkit objects by address.
4. `/opt/homebrew/bin/python3 ~/.agent-guards/ext-guard.py tree .` prints `clean` when the pre-commit hook will pass.

`config.m4` links `AVKIT_FRAMEWORKS` except CoreAudioTypes, which has headers and no library; it stays in the list so the guard reads `kAudioFormatLinearPCM`'s header. It compiles against no other extension's headers. Every source is Objective-C, compiled `-fno-objc-arc`.

CI builds PHP 8.4, 8.5 and 8.6, NTS and ZTS, on `macos-15` (Sequoia) and `macos-26` (Tahoe), with the tap's PHP and test dependencies installed per series and thread mode. The load step checks that avkit loads alone, without appkit, and reads the fixture with avkit alone; Pest then runs with ext-appkit. A pushed `v*` tag runs `.github/workflows/brew.yml`, which asks `php-io-extensions/homebrew-tap` to build and publish that version.
