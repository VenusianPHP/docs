# Overview

![CI](https://github.com/php-io-extensions/glfw/actions/workflows/ci.yml)

[![CI](https://img.shields.io/github/actions/workflow/status/php-io-extensions/glfw/ci.yml?style=flat-square&label=CI)](https://github.com/php-io-extensions/glfw/actions/workflows/ci.yml)

1:1 PHP bindings of GLFW 3.4 for staged windows: initialization, allocator and errors, monitors, video modes and gamma, windows with their hints, attributes and callbacks, input (keys, mouse, cursors, input modes, joysticks, gamepads, clipboard), events and time, OpenGL contexts, Vulkan surfaces, and native handles. Version 0.12.0. Linux and macOS.

Every function GLFW 3.4 exports on Linux and macOS is bound. The four it builds for Windows only (`glfwGetWin32Window`, `glfwGetWin32Adapter`, `glfwGetWin32Monitor`, `glfwGetWGLContext`) are not. Function and constant names are the C names. A handle is one PHP object per native pointer. Dropping the last PHP reference does not destroy the native object.

## Requirements

- GLFW 3.4 or newer. Debian trixie and Raspberry Pi OS ship it as `libglfw3-dev`; Ubuntu 24.04 ships GLFW 3.3.10 and needs a GLFW 3.4 of its own on the pkg-config path, which the Debian installer then builds against.
- PHP 8.4 or newer, NTS or ZTS
- macOS: `brew install glfw`
- Debian trixie and Raspberry Pi OS: `apt install libglfw3-dev`

No Vulkan, X11, Wayland, GLX or EGL headers are needed to build: the extension declares the few Vulkan types and native-access functions it uses with ABI-identical types.

## Install

With the [APT repository](https://github.com/php-io-extensions/apt#install) or [Homebrew tap](https://github.com/php-io-extensions/homebrew-tap#install) configured, choose the package for your PHP. Both package managers install the shared GLFW library with the extension.

```bash
sudo apt install php8.4-glfw
brew install php-io-extensions/tap/php8.4-glfw
```

For thread-safe PHP use `php8.4-zts-glfw`. Replace `8.4` with `8.5` or `8.6` for those series.

Through PIE:

```bash
pie install php-io-extensions/glfw
```

From a checkout:

```bash
./install-macos.sh              # Homebrew php@8.4 and php@8.4-zts
./install-debian-trixie.sh      # Debian trixie / Raspberry Pi OS
```

The macOS installer ad-hoc signs the `.so` and writes `30-glfw.ini`, unless an ini in that PHP's scan directory already loads `glfw`. Pass other PHP binaries as arguments to install those instead.

## Names

Bindings are the C API with these translations:

- An out-parameter is a by-reference parameter (`glfwGetWindowSize($window, $width, $height)`), and so is a struct GLFW fills (`glfwGetGamepadState($jid, $state)` writes a `GLFWgamepadstate`).
- A `GLFWwindow *`, `GLFWmonitor *` or `GLFWcursor *` is a `GLFWwindow`, `GLFWmonitor` or `GLFWcursor` handle; `NULL` is `null`.
- A `const GLFWvidmode *` GLFW returns is a copied `GLFWvidmode`. A list GLFW returns or hands a callback with a count (`glfwGetMonitors`, `glfwGetVideoModes`, `glfwGetRequiredInstanceExtensions`, `glfwGetJoystickAxes`, `glfwGetJoystickButtons`, `glfwGetJoystickHats`, the drop callback's paths) is a PHP list.
- `GLFWgammaramp` holds three lists of 16-bit ints, one length (the C struct's `size`). `GLFWimage` holds RGBA8 pixels as a string of 4 × width × height bytes; `glfwCreateCursor($image, $xhot, $yhot)` takes one, and `glfwSetWindowIcon($window, $count, $images)` takes a list of them and its C count. `GLFWallocator` holds the addresses of three C allocation functions and their user data.
- Addresses and native handles are PHP integers. On 32-bit PHP, a negative address retains all 32 bits. Check for zero to detect a null pointer.
- `glfwGetTimerValue()` and `glfwGetTimerFrequency()` return a decimal string when the unsigned count exceeds `PHP_INT_MAX`.
- A callback is a PHP callable or `null`, called directly from GLFW with the C arguments, a `GLFWwindow` first. A `glfwSet*Callback` returns the callable it replaces, or `null`.
- A C `int` is an `int`, `GLFW_TRUE`/`GLFW_FALSE` included (`glfwInit`, `glfwWindowShouldClose`, focus callbacks). An int argument converts to C `int` as C converts it.
- `pointer()` is the address, 0 once the window or cursor is destroyed or the monitor disconnected; `fromPointer(0)` is `null`.

Failure is `glfwGetError()` or the error callback, as in C. Constants are PHP constants under their C names, with the values of the GLFW header.

The extension refuses a call only where GLFW would crash the process:

- a destroyed window or disconnected monitor (`ValueError`), except where GLFW takes `NULL` (`glfwDestroyWindow`, `glfwMakeContextCurrent`, the monitor and share of `glfwCreateWindow`, the monitor of `glfwSetWindowMonitor`, the window of the clipboard calls, and every cursor);
- an icon or cursor image whose pixels are shorter than 4 × width × height bytes, or a `$count` past the `$images` list;
- a joystick ID outside `GLFW_JOYSTICK_1`…`GLFW_JOYSTICK_LAST` for `glfwSetJoystickUserPointer` and `glfwGetJoystickUserPointer`, the two joystick calls GLFW indexes without checking.

`tests/Probes` shows each crash on a probe build (`GLFW_CONFIGURE="--enable-glfw-probes" ./install-macos.sh`).

## Windows for a game engine

```php
glfwInit();
glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);           // Metal, Vulkan or a CPU blit draws it
$window = glfwCreateWindow(1280, 720, 'Game');
glfwSetWindowSizeLimits($window, 640, 360, GLFW_DONT_CARE, GLFW_DONT_CARE);
glfwSetWindowAspectRatio($window, 16, 9);
glfwSetFramebufferSizeCallback($window, function (GLFWwindow $w, int $width, int $height): void {
    // resize the swapchain to the pixels
});

// Exclusive full screen in the monitor's current mode, and back to a window.
$monitor = glfwGetPrimaryMonitor();
$mode = glfwGetVideoMode($monitor);
glfwSetWindowMonitor($window, $monitor, 0, 0, $mode->width, $mode->height, $mode->refreshRate);
glfwSetWindowMonitor($window, null, 100, 100, 1280, 720, GLFW_DONT_CARE);

// Borderless, always on top, click-through.
glfwSetWindowAttrib($window, GLFW_DECORATED, GLFW_FALSE);
glfwSetWindowAttrib($window, GLFW_FLOATING, GLFW_TRUE);
glfwSetWindowAttrib($window, GLFW_MOUSE_PASSTHROUGH, GLFW_TRUE);

while (glfwWindowShouldClose($window) === GLFW_FALSE) {
    glfwWaitEventsTimeout(1 / 60);
}
glfwDestroyWindow($window);
glfwTerminate();
```

An OpenGL window turns vsync off and on with `glfwSwapInterval(0)` and `glfwSwapInterval(1)` while its context is current.

## Vulkan

On 32-bit PHP, Vulkan surfaces still occupy 64 bits. A surface above `PHP_INT_MAX` is returned as a decimal string. Casting it to an integer loses bits.

On 64-bit PHP, pass handles between GLFW and ext-vulkan using `pointer()` and `fromPointer()` as follows.

```php
$result = glfwCreateWindowSurface($instance->pointer(), $window, 0, $surface);
$vkSurface = VkSurfaceKHR::fromPointer($surface);
```

GLFW finds the Vulkan loader on the dynamic linker's path. Homebrew's loader on macOS is not on it; hand GLFW its `vkGetInstanceProcAddr` before `glfwInit()` with `glfwInitVulkanLoader($address)`.

## Native handles

`glfwGetCocoaWindow`, `glfwGetCocoaView`, `glfwGetCocoaMonitor` and `glfwGetNSGLContext` on macOS; `glfwGetX11*`, `glfwGetWayland*`, `glfwGetGLX*` and `glfwGetEGL*` on Linux; `glfwGetOSMesaContext`, `glfwGetOSMesaColorBuffer` and `glfwGetOSMesaDepthBuffer` on both, for a window made with `GLFW_OSMESA_CONTEXT_API`. Each answers an address or an id, for another extension to adopt (`NSWindow::fromPointer(glfwGetCocoaWindow($window))`). On X11, `glfwSetX11SelectionString` and `glfwGetX11SelectionString` write and read the PRIMARY selection.

## Platform differences

GLFW's own, reported through `glfwGetError()`:

- **Wayland** gives the window's position, opacity and icon, and the monitor's gamma, to the compositor: those calls fail with `GLFW_FEATURE_UNAVAILABLE`. A client is never told it was iconified. A size the program sets is not called back; sizes the compositor sets are. The compositor picks the windowed size after full screen and draws the decorations, so the frame size reads as 0.
- **The Wayland clipboard** is offered to the focused client only: a program whose window has no focus reads `null` with `GLFW_FORMAT_UNAVAILABLE`.
- **Wayland decorations** come from libdecor's GTK 3 plugin by default. In a process that has also loaded GTK 4 (ext-gtk), GTK 3's type registration deadlocks in `glfwShowWindow`; set `glfwInitHint(GLFW_WAYLAND_LIBDECOR, GLFW_WAYLAND_DISABLE_LIBDECOR)` before `glfwInit()` there.
- **macOS** has no window icon (`GLFW_FEATURE_UNAVAILABLE`), reports the current video mode in points and lists modes in pixels, and counts `GLFW_POSITION_Y` from the screen's bottom in GLFW 3.4.0.
- **Focus** is granted by the window manager: macOS refuses activation while the user works in another app, and Wayland compositors give focus on user input.

## Coverage

[SUPPORT.md](https://github.com/php-io-extensions/glfw/blob/v0.12.0/SUPPORT.md) lists every function GLFW 3.4, the floor this extension builds against, declares in `glfw3.h` and `glfw3native.h`, input included, each marked bound or not; the GLFW API badge in the repository README (145 of 149 at v0.12.0) is computed from it. Regenerate both after a binding change, and check them:

```bash
php84 scripts/support.php           # writes SUPPORT.md and the badge
php84 scripts/support.php --check   # exits 1 when either is stale
```

## Tests

The Pest 5 suite needs a display, the loaded extension, `pkg-config` and GLFW development headers. Crash probes are excluded from the normal suite.

```bash
composer install
php -d memory_limit=512M vendor/bin/pest

# Headless Linux
xvfb-run -a -s "-screen 0 1280x1024x24 -noreset" php -d memory_limit=512M vendor/bin/pest
```

On a Linux desktop session over SSH, export `WAYLAND_DISPLAY`, `DISPLAY` and `XDG_RUNTIME_DIR` first.

## License

MIT
