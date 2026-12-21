# Changelog

What changed in this package, newest first.

### 2026-12-20

* **Version**: 0.12.0 in `PHP_VULKAN_VERSION` (`php_vulkan.h`); `branch-alias` `dev-main` is `0.12.x-dev`. Shipped in tag v0.12.0 (`c49aa4e`). Coverage is 115 / 605 (19.0%).
* **32-bit PHP**: on armhf the handle identity key uses all eight bytes, non-dispatchable values pass directly to Vulkan, and command buffers use pointer-width slots for submit, execute and free. `fromPointer` preserves the unsigned address bits, and `pointer()` throws `Error` when the native value cannot fit in a PHP integer. The armhf package tests run under emulation.
* **Newer headers**: Vulkan-Headers 1.4.370 omits the retired portability subset; when the headers lack its guard, `src/portability_subset.h` provides the extension name, structure type and feature layout from 1.4.357 ([constants](/docs/{{version}}/ecosystem/standalone-extensions/vulkan/architecture/constants)).
* **CI**: `ubuntu-24.04`, `macos-15` and `macos-26` × PHP `8.4`, `8.5` and `8.6` × `nts`, `zts`; composer is set up by `setup-php`, and Linux CI installs `libx11-dev`, `libwayland-dev` and `mesa-vulkan-drivers` and checks the pinned 1.4.309 headers by sha256. The test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`). The default suite excludes the crash probes (`phpunit.xml`), which run separately with `vendor/bin/pest tests/Probes` on a probe build.
* **Lavapipe on hosted macOS**: CI and the tap select Mesa Lavapipe for the tests through `scripts/ci-lavapipe.sh`, which checks the driver with `vulkaninfo --summary` and sets `VK_DRIVER_FILES`. Hardware tests still run on a local Mac using MoltenVK.
* **Publishing**: new `.github/workflows/apt.yml` and `.github/workflows/brew.yml` ask `php-io-extensions/apt` and `php-io-extensions/homebrew-tap` to build and publish each pushed `v*` tag. The README and overview list the APT and Homebrew packages for PHP 8.4, 8.5 and 8.6, NTS and ZTS. `composer.json` `extra.venusian.system` adds `libx11-dev` and `libwayland-dev` to the apt build packages, moves `mesa-vulkan-drivers` to apt test packages, and splits the Homebrew packages into build (`vulkan-headers`) and runtime (`vulkan-loader`, `molten-vk`).

### 2026-12-03

* **Linux surfaces**: `VkXlibSurfaceCreateInfoKHR` with `vkCreateXlibSurfaceKHR` and `VkWaylandSurfaceCreateInfoKHR` with `vkCreateWaylandSurfaceKHR`, with `VK_KHR_XLIB_SURFACE_EXTENSION_NAME` and `VK_KHR_WAYLAND_SURFACE_EXTENSION_NAME`, Linux only, loaded with `vkGetInstanceProcAddr` as the Metal surface is. `config.m4` requires the `x11` and `wayland-client` headers on Linux (`libx11-dev`, `libwayland-dev`; headers only), and `install-debian-trixie.sh` checks them. `VkXlibSurfaceCreateInfoKHR::$dpy` at 0 is refused (`vulkan-null-address`), as the Pi's loader segfaults on it; the Wayland `display` and `surface` at 0 are passed through.
* **Buffer copies**: `vkCmdCopyBuffer` with `VkBufferCopy` (`srcOffset`, `dstOffset`, `size`), 1:1.

### 2026-12-02

* **Descriptor pool reset**: `vkResetDescriptorPool`, 1:1. On `VK_SUCCESS` it releases the PHP handles of the pool's descriptor sets and keeps the pool ([handles](/docs/{{version}}/ecosystem/standalone-extensions/vulkan/architecture/handles)).
* **Host image copy properties**: `VkPhysicalDeviceHostImageCopyProperties`, a `pNext` node of `VkPhysicalDeviceProperties2` filled by `vkGetPhysicalDeviceProperties2`; the two layout lists sit beside their counts, read as C's two calls.
* **Addresses**: `VkMemoryToImageCopy::$pHostPointer`, `VkImageToMemoryCopy::$pHostPointer`, `vkCmdPushConstants` `$pValues` and `vkCmdUpdateBuffer` `$pData` are `string|int`: a string's bytes, or a trusted address Vulkan reads or writes in place. A new site, `vulkan-null-address` (probe `tests/Probes/NullAddressTest.php`), refuses the address 0 in all four.

### 2026-11-29

* **Commands and data inputs**: `vkCmdDrawIndirect` and `vkCmdExecuteCommands` are bound, every parameter as C; `pCommandBuffers` is a list of `VkCommandBuffer` beside its count. `vkCmdPushConstants` `$pValues` and `vkCmdUpdateBuffer` `$pData` take a string or an address.

### 2026-11-18

* **Mesh shaders**: `vkCmdDrawMeshTasksEXT`, `vkCmdDrawMeshTasksIndirectEXT` and `vkCmdDrawMeshTasksIndirectCountEXT` (`VK_EXT_mesh_shader`), with the proc from `vkGetDeviceProcAddr` on the device at the end of the command buffer's parent chain; `VkPhysicalDeviceMeshShaderFeaturesEXT` (a `pNext` node both ways), `vkGetPhysicalDeviceProperties2` with `VkPhysicalDeviceProperties2`, and `VkPhysicalDeviceMeshShaderPropertiesEXT` (output only). `vkGetPhysicalDeviceFeatures` is bound.
* **Render pass extensions**: `vkCreateRenderPass2` (Vulkan 1.2) with `VkRenderPassCreateInfo2`, `VkAttachmentDescription2`, `VkAttachmentReference2`, `VkSubpassDescription2` and `VkSubpassDependency2`, begun with `vkCmdBeginRenderPass`; `VK_EXT_multisampled_render_to_single_sampled` with `VkMultisampledRenderToSingleSampledInfoEXT` (chains on `VkSubpassDescription2->pNext`) and `VkPhysicalDeviceMultisampledRenderToSingleSampledFeaturesEXT`; `vkGetPhysicalDeviceImageFormatProperties` with `VkImageFormatProperties`; `vkCmdClearColorImage`.
* **Tests**: the mesh shader and multisampled rendering tests run on a Vulkan 1.4 device with the required features, lavapipe on this Mac, as MoltenVK lists neither extension.

### 2026-11-15

* **Loads on a Vulkan 1.3 loader**: `vkCopyMemoryToImage`, `vkCopyImageToMemory` and `vkTransitionImageLayout` come from `vkGetDeviceProcAddr` at the call and are refused through `vulkan-no-proc` where the device has none, instead of being linked. The constants `VK_QUEUE_FAMILY_EXTERNAL` and `VK_QUEUE_FAMILY_FOREIGN_EXT` are registered.

### 2026-11-14

* **Compute and image copies**: `vkCreateComputePipelines` with `VkComputePipelineCreateInfo`, `vkCmdDispatch`, `vkCmdCopyImage` with `VkImageCopy`, and `VkDescriptorBufferInfo` in `VkWriteDescriptorSet::$pBufferInfo` for storage and uniform buffer descriptors.

### 2026-11-08

* **vkGetInstanceProcAddr**: bound 1:1, `vkGetInstanceProcAddr(?VkInstance $instance, string $pName): int` (the address as an int, `0` is `NULL`; a released instance is refused like any dispatchable handle). `vkGetInstanceProcAddr(null, 'vkGetInstanceProcAddr')` is the loader's address, which ext-glfw's `glfwInitVulkanLoader()` takes and which another library's `dlsym()` (ext-posi) compares to tell whether two sides use one loader.
* **Host copies, no FFI**: `vkCmdUpdateBuffer`, `vkCopyMemoryToImage`, `vkCopyImageToMemory`, `vkTransitionImageLayout` and the structs `VkMemoryToImageCopy`, `VkImageToMemoryCopy`, `VkCopyMemoryToImageInfo`, `VkCopyImageToMemoryInfo`, `VkHostImageLayoutTransitionInfo`, `VkPhysicalDeviceHostImageCopyFeatures` (a `pNext` node, written back by `vkGetPhysicalDeviceFeatures2`); constant `VK_API_VERSION_1_4`. `pHostPointer` is a PHP string (a read fills the caller's string of the size to read). No test uses FFI. MoltenVK, ZTS: 32 passed, 3 skipped (the Linux tests). Tagged v0.11.1.

### 2026-11-06

* **1:1 sweep**: counts are explicit arguments and struct members, enumerate calls take `?int &count` and `?array &list` as C's two calls, `pAllocator` and `pipelineCache` are int addresses (0 is `NULL`), `VkBool32` is bool, SPIR-V is `codeSize` + `pCode`, destroys take `null`, `fromPointer(0)` is `null`. `VkCopyDescriptorSet` and `VkBufferMemoryBarrier` are bound. `vkSetHdrMetadataEXT` is void.
* **Removed**: `vk_read_mapped`, `vk_write_mapped`, `vk_close_fd`, `vk_loader_path`, `VK_NULL_HANDLE` and the Wayland/XCB/Xlib names. They are not Vulkan.
* **Refusals**: four sites in `bindings.json`, each with a probe in `tests/Probes`: `vulkan-list-count`, `vulkan-bytes-length`, `vulkan-null-dispatchable`, `vulkan-no-proc` ([bindings](/docs/{{version}}/ecosystem/standalone-extensions/vulkan/api/bindings)). Probes need `--enable-vulkan-probes`.
* **Tests**: Homebrew PHP 8.4 NTS and ZTS, 44 passed, 3 skipped each.

### 2026-10-28

* **Version**: 0.11.0 in `PHP_VULKAN_VERSION` (`php_vulkan.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change.
* **Coverage**: `scripts/support.php` writes `SUPPORT.md` and the README's API badge from vk.xml at Vulkan-Headers v1.4.309 (the floor). `--check` exits 1 when the list or badge is stale. 97 / 605 (16.0%).

### 2026-10-09

* `extra.venusian.system` in composer.json: the apt packages `venusian build` installs to compile the extension, the run-time packages a `.deb` carrying it depends on or recommends beyond what `dpkg-shlibdeps` sees, and the Homebrew packages for a dev install.

### 2026-10-08

Staged-window presentation: incremental present regions, present id and `vkWaitForPresentKHR`, the present id / wait feature structs, HDR metadata, and the five extension-name constants. `vulkan_u64_list` moved to the runtime. Suite: Homebrew php@8.4 NTS and ZTS 28 passed, 3 skipped; Pi (V3DV) 30 passed, 1 skipped, the present with regions, id and wait included.

### 2026-10-06

`VkMemoryDedicatedAllocateInfo`; the X11 surface extension names (`VK_KHR_xcb_surface`, `VK_KHR_xlib_surface`). Suite: Homebrew php@8.4 NTS and ZTS 26 passed, 2 skipped; Pi 27 passed, 1 skipped.

The generator writes everything the committed stub holds: `VK_API_VERSION_1_1`, the Wayland surface and properties2 names. A descriptor `vkGetMemoryFdKHR` handed out is closed with `posix_close()` of ext-posi. Suite: Homebrew php@8.4 NTS and ZTS 24 passed, 2 skipped; Pi 25 passed, 1 skipped.

### 2026-10-05

MoltenVK. `vkGetPhysicalDeviceFeatures2` fills `VkPhysicalDeviceFeatures2` and a chained `VkPhysicalDevicePortabilitySubsetFeaturesKHR` in place (`VK_ENABLE_BETA_EXTENSIONS` before `<vulkan/vulkan.h>`). The test helpers enable `VK_KHR_portability_enumeration` and `VK_KHR_portability_subset` only where the loader and the device list them. On this M1 Pro, MoltenVK 1.4.2 reports `triangleFans` true, `pointPolygons` false, and depth-stencil `D32_SFLOAT_S8_UINT` only. A `VkSurfaceKHR` over ext-metal's `CAMetalLayer` carries a swapchain. Suite: Homebrew php@8.4 NTS and ZTS 22 passed, 2 skipped, 1221 assertions; Pi 23 passed, 1 skipped, 1223 assertions.

### 2026-10-05

Created the bundle for 0.10.0. The extension binds Vulkan 1:1 against the system loader: instance and device, memory and images, render passes and pipelines, commands and fences, surfaces and swapchains, and Linux dmabuf export. Constants are generated from the Pi's `vulkan_core.h` 1.4.309. The suite is 20 passed (1210 assertions) on the Pi (Mesa 26.2 V3DV) with `WAYLAND_DISPLAY=wayland-0`, and 5 passed, 15 skipped (1147 assertions) on Homebrew PHP 8.4 NTS and ZTS. The Mac skips every test that opens a device: MoltenVK needs the portability flags of slice 5. The gate is a stencil-then-cover triangle into a 4× image, resolved in the render pass, blitted, copied out, and read back.
