# Session

`NSApplication` launched once, Dock presence while connected, an event pump with a budget, and a wake from the event loop.

## Classes

Three classes, on Topside's toolkit layer:

| Class | Extends / implements | Job |
|---|---|---|
| `AppkitAdapterDriver` | `Surface\Toolkits\Drivers\ToolkitAdapterDriver` | Refuses off macOS and without ext-appkit; declares `AppkitWindow` as its window class, `AppkitMenuBar` as its menu bar and the primitive map. |
| `AppkitSession` | `Surface\Toolkits\ToolkitSession` | Builds the `Appkit` toolkit once: sets the delegate, then `finishLaunching()`. Applies the colour scheme and shows the About panel. |
| `Appkit` | `Surface\Contracts\Toolkits\Toolkit` | The AppKit calls below. |

The window list and the settle after each pump are Topside's (`ToolkitSession`).

## Calls

| When | AppKit calls |
|---|---|
| Built (once per process) | `NSApplication::sharedApplication()`; when it has no delegate, an `ObjCDelegate('NSApplicationDelegate')` that answers no selector (SDL's video subsystem makes itself the delegate of an application that has none); `finishLaunching()`. |
| `connect()` | Activation policy `REGULAR` (a Dock icon) and `activateIgnoringOtherApps(true)`. |
| `disconnect()` | Activation policy `PROHIBITED`. |
| `pump($ns)` | `nextEventMatchingMaskUntilDateInModeDequeue(ANY, until, NSDefaultRunLoopMode, true)` in a loop: the first wait runs until now plus the budget, the rest until `distantPast` (no wait). Each event goes to `sendEvent()` unless a withholder filter keeps it, then the after-dispatch callbacks run. Then `updateWindows()`. |

One application per process, so there is one session per process. Building the driver starts nothing; the `NSApplication` is touched when the session is built.

## Withholding events

`withhold($owner, $filter)` and `stopWithholding($owner)` fill the session's `withholders`: a filter that answers true for an event keeps it from `sendEvent()`. The [menu bar](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/windows-and-menus#menu-bar) uses them for bare keys. The session also has an after-dispatch list that runs after each event the pump took; nothing adds to it yet.

## Wake

`wakeDescriptor($fd)` puts a `CFFileDescriptor` on the loop's descriptor and adds it to the main run loop in the common modes. Its callout posts an `APPLICATION_DEFINED` event at the front of the queue, which ends the pump's wait, so an event loop on kqueue or epoll cuts the toolkit's sleep short. The callout is one-shot: each `pump()` enables `kCFFileDescriptorReadCallBack` again.

## Colour scheme

`applyColorScheme()` sets `NSApplication.appearance`: `NSAppearanceNameDarkAqua` for dark, `NSAppearanceNameAqua` for light, and `nil` for system, which follows the system's setting.

## About panel

`showAbout()` shows AppKit's standard About panel with the application's fields: name, version and copyright. A field not given is an empty string, because without one AppKit shows the PHP binary's own. Credits go in as an `NSAttributedString`, the only form the panel takes.
