# Windows and menus

An `NSWindow` wired to Topside's window lifecycle, alerts and save panels as sheets, and a menu bar with one `NSMenu` per window and one for none key.

## Window

`AppkitWindow` extends `Surface\Toolkits\ToolkitWindow`. The close path, confirm-close, `close()` from code, resize mail and the `settle()` call after each pump are Topside's. This class builds the native window and connects its delegate to them.

```php
$window = $driver->open('main', 400, 300);
$window->setTitle('Main Window')->present();
```

### Native window

* `ObjCKeyWindow::initWithContentRectStyleMaskBackingDefer`: titled, closable, miniaturizable and resizable; buffered.
* `setReleasedWhenClosed(false)`, the title is the window's name, `center()`, and `setAutorecalculatesKeyViewLoop(true)`, so Tab walks views in on-screen order.
* `native()` is the `NSWindow`. `size()` is the content view's frame in points; it throws once the window is closed.
* `adapter()` is the `AppkitAdapterDriver` that opened the window.

### Delegate

One `ObjCDelegate('NSWindowDelegate')`, kept on the window because AppKit holds delegates weakly.

| Selector | Goes to |
|---|---|
| `windowDidBecomeKey:` | `gainedFocus()`, which shows the window's [bar](#menu-bar) there and then, then `WindowFocused`. |
| `windowDidResignKey:` | `lostFocus()`: the default bar. |
| `windowShouldClose:` | `allowsUserClose()`: false keeps the window while it is confirming. |
| `windowWillClose:` | The close path. |
| `windowDidResize:` | `resized()` with the content view's size: one `WindowResized` per pump. |
| `windowDidChangeBackingProperties:` | `WindowScaleChanged` when the backing scale differs from the last one posted. |

### Present and close

* `present()`: a child window begins a sheet on its parent (presenting a hidden parent first); a top-level window activates the app and runs `makeKeyAndOrderFront`.
* `closeNative()` is `NSWindow::close()`. It sends `windowWillClose:` and skips `windowShouldClose:`, so a confirming window closes too.
* `releaseNative()` drops the content constraints and sets the delegate to null before letting the window go, because the `NSWindow` can outlive the PHP object.

### Alert

`showAlert()` begins an `NSAlert` as a sheet on the window (`beginSheetModalForWindowCompletionHandler`), with the buttons added in order, the first rightmost. Every button's key equivalent is set: Return on the default, Esc on the cancel. A button holds one key, so when the default is also the cancel, Esc presses none, as in every AppKit alert. The style maps to `NSAlertStyle` (info, warning, critical), and a suppression text becomes the alert's suppression button. There is no title, because a sheet has none. `closeAlert()` ends the sheet before the window closes.

### Save panel

`showSave()` begins an `NSSavePanel` as a sheet on the window. The request's name is the panel's `nameFieldStringValue`, its directory the `directoryURL` (`NSURL::fileURLWithPath`), and its title the panel's `message`, because a sheet has no title bar. AppKit asks itself before replacing a file. The completion handler answers `saveAnswered()` (the `SaveAnswered` mail) with the panel's `URL()->path()` for `NSModalResponseOK` and null otherwise. `closeSave()` ends the sheet with `NSModalResponseCancel` before the window closes; the handler then finds the panel gone and posts nothing.

### Opening a URL

`openUrl()` calls `NSWorkspace::sharedWorkspace()->openURL()` with the address as an `NSURL`.

### Not ported yet

The package's own notes list these as not ported from the bridge-era window: focus tracking, window and button-role keys, right clicks, and the clipboard compare on key. A button's Return and Esc roles still work as key equivalents (see [Primitives](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/primitives)), and every primitive has `focus()` and `hasFocus()`.

## Menu bar

`AppkitMenuBar` is Topside's `TKMenuBar` on AppKit. It is told single operations (`insert`, `remove`, `move`, `change`) and keeps no rule of the menus. `show()` is `setMainMenu`, called from `windowDidBecomeKey:` and, for the default bar, from `windowDidResignKey:`.

### Natives

| What | How |
|---|---|
| A node's place | After the last native of the sibling before it. Indexes cannot be counted, because macOS appends items of its own. |
| A choice | One item per option, with its state. |
| Disabled in a menu | An item has no action; a submenu has an action its target does not answer. Submenus validate, so `setEnabled` is ignored there. |
| Disabled in the bar | `setEnabled`: the bar does not validate. |
| Edit, window and hide kinds | AppKit's selectors with no target, up the responder chain. Paste and Match Style is `pasteAsPlainText:` (a field editor is an `NSTextView`). |
| Quit, replaced kinds, the app's items | An `ObjCTarget` calling `activated(uuid)`; it holds the bar weakly. |
| About panel | `AppkitSession::showAbout()`. See [Session](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/session#about-panel). |

### A key with no Primary, Ctrl or Alt

AppKit asks the main menu before the focused view. `AppkitMenuKeys` withholds such an event from the pump and dispatches it with those items' key equivalents off, so the widget gets it. When no responder uses it, the window's `keyDown:` gives it to the menu.

A text view passes nothing on. With one focused, the menu is asked first only for the keys text does not use: F1 to F12, except F5 alone (`complete:` in the system's `StandardKeyBinding.dict`).

### What macOS does by itself

Measured on 2026-11-22:

* A menu titled Edit gets AutoFill, Start Dictation and Emoji & Symbols. A full screen item's key is shown as Fn-F, with Ctrl-Cmd-F on a hidden alternate.
* Each `setMainMenu` adds more hidden copies of those. `show()` removes exact repeats.
* macOS matches a key equivalent on the event's key, so a rebuilt `NSEvent` (one given a window number) does not match as a real one does.
* Cmd-Shift-Q and Cmd-Shift-/ do not reach an item.

### Checked

`tests/Windowless` runs on NTS and ZTS with nothing on screen. Not checked there, because a hidden window cannot be key: AppKit routing a real key press, the edit items through the responder chain, the About panel shown, and the swap from a real focus change.
