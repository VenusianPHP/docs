# Changelog

What changed in this package, newest first.

### 2026-12-21

* **Version**: 0.12.0 in `PHP_GLFW_VERSION` (`php_glfw.h`); `branch-alias` `dev-main` is `0.12.x-dev`. Shipped in tag v0.12.0 (`a2f412a`).
* **CI**: `ubuntu-24.04`, `macos-15` and `macos-26` × PHP `8.4`, `8.5`, `8.6` × `nts`, `zts`, with Composer installed. Linux builds GLFW 3.4 from its release tarball, checked against its sha256, and installs Xvfb and the Mesa GL/EGL libraries. The test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`) and runs in CI, under `xvfb-run` on Linux. The default suite excludes crash probes (`phpunit.xml`). 0.12.0 uses standard `offsetof` for PHP 8.6.
* **32-bit PHP**: image pixel lengths use 64-bit arithmetic; `glfwGetTimerValue()` and `glfwGetTimerFrequency()` return a decimal string when the unsigned count exceeds `PHP_INT_MAX`, as does a 32-bit Vulkan surface output from `glfwCreateWindowSurface()`. Addresses are signed `int`s retaining the address bits.
* **Cocoa OpenGL**: hosted Sequoia and Tahoe runners can create Cocoa windows while NSGL reports `GLFW_FORMAT_UNAVAILABLE`; the test helper skips only tests that need that OpenGL context, and the Cocoa window, view and monitor checks run on their own. [platform facts](/docs/{{version}}/ecosystem/standalone-extensions/glfw/architecture/platform-facts)
* **Packages**: new `.github/workflows/apt.yml` and `brew.yml` ask `php-io-extensions/apt` and `php-io-extensions/homebrew-tap` to build and publish each pushed `v*` tag. In `extra.venusian.system`, apt `depends`/`recommends` become `build` (`libglfw3-dev`) and `test` (pkgconf, GLFW, Xvfb, Mesa and fonts). The README adds APT and Homebrew install lines. [build](/docs/{{version}}/ecosystem/standalone-extensions/glfw/runbooks/build-install-test)

### 2026-12-04

* **The rest of the API**: 37 functions. `glfwInitAllocator`; the monitor and window user pointers; `glfwSetCharModsCallback`, `glfwSetDropCallback`; `glfwGetInputMode`, `glfwSetInputMode`, `glfwRawMouseMotionSupported`, `glfwGetKeyScancode`, `glfwSetCursorPos`, `glfwGetMouseButton`; cursors (`glfwCreateCursor`, `glfwCreateStandardCursor`, `glfwDestroyCursor`, `glfwSetCursor`); the 13 joystick and gamepad functions; the clipboard; the X11 PRIMARY selection on Linux; `glfwGetOSMesaColorBuffer`, `glfwGetOSMesaDepthBuffer` and `glfwGetOSMesaContext` on both platforms. Classes `GLFWcursor`, `GLFWgamepadstate`, `GLFWallocator`, and the 83 input, cursor, joystick, hat and gamepad constants of `glfw3.h`. `glfwTerminate` releases every cursor. [bindings](/docs/{{version}}/ecosystem/standalone-extensions/glfw/api/bindings), [handles and callbacks](/docs/{{version}}/ecosystem/standalone-extensions/glfw/architecture/handles-and-callbacks)
* **Refusals**: `glfw-icon-pixels-length` now covers the cursor image too, through the single-image helper `glfw_image_from` shared with the icon list. New site `glfw-joystick-id`: `glfwSetJoystickUserPointer` and `glfwGetJoystickUserPointer` check the ID only with `assert()`, then index the joystick array, so an ID past `GLFW_JOYSTICK_LAST` is refused. `OSMesaContext` maps to `int`.
* **Not bound**: `glfwGetWin32Window`, `glfwGetWin32Adapter`, `glfwGetWin32Monitor`, `glfwGetWGLContext`, which GLFW 3.4 builds only for Windows. Coverage 145 / 149 (97.3%).

### 2026-12-03

* **Fix: the Debian installer verifies glfw.** Its last step checked `function_exists("SDL_Init")`, taken from the SDL installer, so it exited 1 after installing `glfw.so` correctly; it checks `glfwInit`.

### 2026-12-02

* **Closed — GLFW 3.3 hosts**: `install-debian-trixie.sh` chose its GLFW twice: the preflight on the caller's pkg-config path, then the build on the distro directory only, so a host with a GLFW 3.4 of its own and the distro's 3.3.10 passed the preflight and failed `configure`. It now chooses once (the distro's when it is 3.4 or newer, else the caller's `glfw3 >= 3.4`, else it stops naming both), prints the choice, and takes the preflight, `PKG_CONFIG_PATH`, the include path and the library path from it. Ubuntu 24.04 ships 3.3.10 and needs a GLFW 3.4 of its own on the pkg-config path. [build](/docs/{{version}}/ecosystem/standalone-extensions/glfw/runbooks/build-install-test)

### 2026-10-28

* **Version**: 0.11.0 in `PHP_GLFW_VERSION` (`php_glfw.h`), `AGENTS.md`, README and the index; `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change. First tag since v0.10.0.

### 2026-10-09

* `extra.venusian.system` in composer.json: the apt packages `venusian build` installs to compile the extension, the run-time packages a `.deb` carrying it depends on or recommends beyond what `dpkg-shlibdeps` sees, and the Homebrew packages for a dev install.

### 2026-10-08

* Bundle created with ext-glfw 0.10.0: plain C, GLFW 3.4, input excluded. 83 functions plus 4 native on macOS (Cocoa, NSGL) or 12 on Linux (X11, Wayland, GLX, EGL), 5 classes, every non-input constant. Suite 57 tests: macOS NTS + ZTS (55 passed, 2 Linux-only skipped), Pi 5 ZTS under labwc Wayland (53 passed, 4 skipped). [bindings](/docs/{{version}}/ecosystem/standalone-extensions/glfw/api/bindings), [handles and callbacks](/docs/{{version}}/ecosystem/standalone-extensions/glfw/architecture/handles-and-callbacks), [platform facts](/docs/{{version}}/ecosystem/standalone-extensions/glfw/architecture/platform-facts), [build](/docs/{{version}}/ecosystem/standalone-extensions/glfw/runbooks/build-install-test), [adding a binding](/docs/{{version}}/ecosystem/standalone-extensions/glfw/runbooks/adding-a-binding).
