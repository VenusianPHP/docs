# Handles and callbacks

One PHP object per GLFW pointer, released when GLFW frees it; PHP callables stored per window and in globals, cut off at request end.

## Handles

`GLFW_G(boxes)`: native address → zend_object, live handles only, not refcounted. `glfw_box` answers the existing object or makes one; `fromPointer` boxes a trusted address (0 → null).[^runtime]

Release (pointer cleared, entry dropped; `pointer()` → 0; as a required argument → `ValueError` "GLFWwindow has been destroyed" / "GLFWmonitor has been disconnected", site `glfw-released-handle` in `glfw_handle_ptr`, since GLFW checks only with assert() and dereferences; where GLFW takes NULL — `glfw_optional_ptr` — the NULL passes through):[^glfw3]

* `glfwDestroyWindow` — that window, after its callbacks are dropped.
* `glfwDestroyCursor` — that cursor.
* `glfwTerminate` — every window, cursor and monitor.
* Monitor callback with GLFW_DISCONNECTED — that monitor, after the callback ran.

GLFW takes NULL for every cursor argument (`glfwSetCursor`: the default arrow; `glfwDestroyCursor`: nothing), so a cursor never reaches `glfw_handle_ptr`, and `GLFWcursor`'s private constructor refuses nothing: a cursor object with no pointer is a released one. `GLFWwindow`'s and `GLFWmonitor`'s throw (`GLFW_POINTER_METHODS`; the cursor has `GLFW_ADDRESS_METHODS` only).[^runtime]

Dropping the last PHP reference frees the PHP object only; the native window or cursor lives until `glfwDestroyWindow`/`glfwDestroyCursor`/`glfwTerminate`.

## Callbacks

* Window: `GLFW_G(window_callbacks)` GLFWwindow* → one zval slot per window callback (`GLFW_CB_COUNT`, 17); a C trampoline per callback type looks the slot up and calls it with `(GLFWwindow, …args)`. Setting null clears the slot and the GLFW callback. Every set-callback function returns the previous callable (moved out of the slot) or null, as GLFW returns the previous function.[^glfw3]
* Error, monitor, joystick: one zval each in globals.
* A callback does not run while an exception is pending; an exception thrown inside one surfaces from the GLFW call that dispatched it (Cocoa resizes synchronously: from `glfwSetWindowSize`; elsewhere from the event pump).
* RSHUTDOWN: GLFW told to stop calling (error, monitor, joystick, every slot of every window), then callables freed.[^runtime]

[^runtime]: Handle table and callback storage
[^glfw3]: Trampolines and release points
