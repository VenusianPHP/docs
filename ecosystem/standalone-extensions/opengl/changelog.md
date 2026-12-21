# Changelog

What changed in this package, newest first.

### 2026-12-20

* **Version**: 0.12.0 in `PHP_OPENGL_VERSION` (`php_opengl.h`) and `composer.json`; `branch-alias` `dev-main` is `0.12.x-dev`. Shipped in tag v0.12.0 (`04df8e1`). Coverage is 127 / 579 (21.9%), up from 115 / 579 (19.9%). [bindings](/docs/{{version}}/ecosystem/standalone-extensions/opengl/api/bindings)
* **Uniform blocks and texture formats**: `glGetUniformBlockIndex`, `glUniformBlockBinding` and `glBindBufferRange`, with `GL_UNIFORM_BUFFER`, `GL_UNIFORM_BUFFER_OFFSET_ALIGNMENT`, `GL_MAX_UNIFORM_BLOCK_SIZE` and `GL_INVALID_INDEX`; the integer and float texture constants `GL_R8UI`, `GL_R32UI`, `GL_RED_INTEGER`, `GL_RG`, `GL_RG32F`, `GL_RGBA32F`. All are in both GL 4.1 core and ES 3.0; `glTexBuffer` is not (ES 3.2), so it stays unbound.
* **Extension queries and BGRA**: `glGetStringi` with `GL_EXTENSIONS` and `GL_NUM_EXTENSIONS`; an index past `GL_NUM_EXTENSIONS` goes to GL, which answers `GL_INVALID_VALUE` and NULL. `GL_BGRA` (desktop OpenGL, macOS only) and `GL_BGRA_EXT` (EXT_texture_format_BGRA8888, Linux only, where the context lists the extension) are each declared under `#ifdef`; the pixel tables size a `GL_BGRA_EXT` string as four bytes a pixel, and `<GLES2/gl2ext.h>` is included on Linux. `GL_LESS`. `glVertexAttribIPointer`, an integer attribute beside `glVertexAttribPointer`, its offset an `int`.
* **Samplers and instanced draws**: `glGenSamplers`, `glBindSampler`, `glSamplerParameteri`, `glDeleteSamplers`, `glVertexAttribDivisor`, `glDrawArraysInstanced`, `glDrawElementsInstanced`, and `GL_FRAMEBUFFER_UNDEFINED`, `GL_SRC_COLOR`, `GL_ONE_MINUS_SRC_COLOR`, `GL_DST_COLOR`, `GL_ONE_MINUS_DST_COLOR`, `GL_DST_ALPHA`, `GL_ONE_MINUS_DST_ALPHA`, `GL_FUNC_SUBTRACT`, `GL_FUNC_REVERSE_SUBTRACT`, `GL_MIN`, `GL_MAX`, `GL_LEQUAL`, `GL_GREATER`, `GL_GEQUAL`, `GL_INCR`, `GL_DECR`, `GL_REPEAT`, `GL_MIRRORED_REPEAT`. Each is core in OpenGL 4.1 and OpenGL ES 3.0. `glGenSamplers` and `glDeleteSamplers` use the existing name helpers and the `opengl-list-count` site; no new refusal.
* **0.12.0 fixes**: standard C `offsetof` replaces `XtOffsetOf` for PHP 8.6. Pixel upload sizing checks each multiplication and addition, and a span that would overflow `size_t` saturates at `SIZE_MAX`, so the length check rejects any PHP string, including on armhf. Mapped addresses may have the sign bit set. [data](/docs/{{version}}/ecosystem/standalone-extensions/opengl/architecture/data)
* **Tests**: Pest 5 uses ext-posi for pixel readback (`require-dev` `ext-posi`); `readPixels()` used ext-fb's `FbBuffer`, which no machine loads. Tests check a completed fence without a deadline, draw indexed instances into a framebuffer, and compare R32UI bytes with full shader integer precision. The suite no longer relies on an unterminated EGL list or a particular driver error order, and the macOS test context drops `kCGLPFAAccelerated`.
* **CI**: `ubuntu-24.04`, `macos-15` and `macos-26` × PHP `8.4`, `8.5`, `8.6` × `nts`, `zts`. CI now builds ext-posi and runs the Pest 5 suite; before, it only built and loaded the module.
* **Packaging**: new `.github/workflows/apt.yml` and `.github/workflows/brew.yml` ask `php-io-extensions/apt` and `php-io-extensions/homebrew-tap` to build and publish each pushed `v*` tag. The Mesa packages `libegl-mesa0` and `libgl1-mesa-dri` moved from `recommends` to `runtime` in `extra.venusian.system.apt`.

### 2026-11-06

* **ext-guard**: enrolled; `bindings.json` holds six refusal sites, each with a probe in `tests/Probes` run on a `--enable-opengl-probes` build (`OPENGL_PROBE_OFF=<site>` turns one off): `opengl-no-context` (macOS), `opengl-attrib-terminator` (CGL), `opengl-bytes-length`, `opengl-null-address`, `opengl-list-count`, `opengl-wl-null-window` (Linux). The over-read probes run the crash under libgmalloc on macOS. [Data](/docs/{{version}}/ecosystem/standalone-extensions/opengl/architecture/data).
* **Dropped refusals**, none of which crashed with the check off on macOS or Linux (x86_64 Ubuntu 24.04, Mesa): released handles, 32-bit and ≥ 0 ranges, negative `glGen*` counts and `eglChooseConfig` size, the `glClientWaitSync` timeout, `wl_egl_window_create` sizes and surface 0, an empty `CGLSetParameter` list, the damage extension string, an unterminated EGL attribute list, the format/type pairs the old table could not size (the table is now complete; GL refuses the rest without reading). The no-context check is macOS only.
* **API, 1:1**: counts are their own parameters (`glDelete*`, `glDrawBuffers`, `glShaderSource` with its `$length`, `glUniformMatrix4fv`, `eglSwapBuffersWithDamageKHR`); `glGen*` and the info logs write by reference; `glReadPixels` writes to an address only (the string mode is gone); `CGLDestroyPixelFormat` returns its `CGLError`, `CGLErrorString` `?string`; `pointer()` is 0 once released, `fromPointer` `?static`; `EGL_DEFAULT_DISPLAY` removed (a pointer cast in C); `eglGetPlatformDisplay` attributes are full `EGLAttrib`; releasing the current context makes no extra call.
* **Fix**: `glGetIntegerv` wrote into a 4-int stack array; Mesa's `GL_COMPRESSED_TEXTURE_FORMATS` (66) smashed the stack. It is sized from the state tables now and returns every value.
* Homebrew PHP 8.4 NTS and ZTS: 61 passed, 8 skipped (Linux only), probe build included. x86_64 PHP 8.4 NTS, surfaceless EGL: 59 passed, 9 skipped. Not run: the Wayland window tests and the Pi.

### 2026-10-28

* **Version**: 0.11.0 in `PHP_OPENGL_VERSION` (`php_opengl.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change.
* **Coverage**: `scripts/support.php` writes `SUPPORT.md` and the README's API badge over the floors: OpenGL 4.1 core profile, OpenGL ES 2.0 / 3.0, EGL 1.0–1.5 from the Khronos registries, plus every CGL function of the macOS SDK's OpenGL.framework headers. Extensions are not counted. `--check` exits 1 when the list or badge is stale. 115 / 579 (19.9%).

### 2026-10-09

* `extra.venusian.system` in composer.json: the apt packages `venusian build` installs to compile the extension, the run-time packages a `.deb` carrying it depends on or recommends beyond what `dpkg-shlibdeps` sees, and the Homebrew packages for a dev install.

### 2026-10-08

EGL window surfaces (`eglCreateWindowSurface`, `wl_egl_window_create/resize/destroy`, wayland-egl now required on Linux), `eglGetConfigAttrib`, `eglSurfaceAttrib`, the colour-space / SMPTE 2086 / CTA 861.3 / float-config constants, `GL_RGBA16F`, `GL_HALF_FLOAT`, `GL_RGB10_A2`, `GL_UNSIGNED_INT_2_10_10_10_REV`; strings sized for half-float and 10-bit pixels. Pi 5 Mesa (labwc) lists `EGL_KHR_gl_colorspace` and `EGL_EXT_pixel_format_float` only: no scRGB, PQ or P3 colour space. Its configs come deepest first (10, 8, 16 bit), and only 8-bit ones take a colour-space attribute; it accepts SMPTE 2086 attributes without listing the extension. Suite: Pi 30 passed; php84/zhp 25 passed, 5 skipped.

EGL swap interval, surface queries, and the swap with damage (`EGL_KHR_swap_buffers_with_damage`, present on the Pi's Mesa through a Wayland EGL window). Creating a GLFW window releases the thread's current context: the test restores the one taken before. Suite: Pi 26 passed; Homebrew PHP 8.4 NTS and ZTS 24 passed, 2 skipped (EGL is the Linux build).

### 2026-10-04

Created the bundle for 0.10.0. The extension binds the shared OpenGL 4.1 core / OpenGL ES 3 calls, CGL on macOS, and EGL on Linux. The suite is 21 tests: 271 assertions on Homebrew PHP 8.4 NTS and ZTS, 298 assertions on the Pi (the EGL stub declares more constants than the CGL stub). Gate: stencil-then-cover triangle, 4× MSAA, blit resolve, read back, on CGL and on surfaceless EGL. The hypotenuse is neither solid colour on either. GLES rejects `GL_RGB` into a `GL_RGBA8` texture; the sizing test drains that error.

### 2026-10-05

Added `eglGetCurrentDisplay()`, `eglGetCurrentSurface()`, `EGL_DRAW` and `EGL_READ`: a caller that switches contexts puts back the display and surfaces with the context. Suite 22 tests on the Mac and the Pi (307 assertions there).

Added the four pixel-store skip constants. Strings for uploads and reads are sized with the skips: a skip left by another caller made `glReadPixels` write past a string sized without them. Suite 23 tests on Homebrew PHP 8.4 NTS and ZTS and the Pi.

### 2026-10-06

Added `GL_DRAW_FRAMEBUFFER_BINDING` and `GL_READ_FRAMEBUFFER_BINDING`: a caller reads which framebuffer a toolkit bound before its render callback. Suite 24 tests on the Mac and the Pi.
