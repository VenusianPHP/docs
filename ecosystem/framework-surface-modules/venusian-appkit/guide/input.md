# Input

How user input reaches a Venusian app on AppKit: the controls' own mail, menu key equivalents with bare keys left to the focused control, the cursor, clickable groups, and the tracking AppKit does itself.

## Where input comes from

v0.11.3 has no input engine of its own. The HumanInput `appkit` engine and the `gamecontroller` pad source of the bridge era are not in the package, and it no longer requires `venusian-surface/human-input`. Input is what AppKit's controls report, and each primitive posts Topside's mail for what the user does:

* A button posts `ButtonClicked`; a check box, switch, toggle button, slider, dropdown, segmented control, date picker and tab view post the user's change; a text input posts typing and Return (the delegate's `insertNewline:`, and the action also fires when editing ends); a combo box posts typing, a completion and a pick; a split view posts `SplitMoved`; list view and collection view post an activation (Return or a double click, or a click); a scroll view posts scroll mail when its clip view's bounds change.
* A change made from code posts nothing, and neither does a disabled primitive or a removed one. A disabled container's state reaches the controls inside it (see [Primitives](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/primitives#enabled-state)).
* A group made clickable posts the click with x and y from its top-left, unless a button or text field inside it takes the click first.
* A web view posts `WebViewLoaded` and `WebViewFailed`; a video posts `VideoPlaying`, `VideoEnded` and `VideoFailed`.

## Keys

* **Menu key equivalents.** Shortcuts on menu items become key equivalents of the window's `NSMenu`.
* **Bare keys.** AppKit asks the main menu before the focused view, so a key with no Primary, Ctrl or Alt would reach an item before the widget. `AppkitMenuKeys` withholds such an event from the pump and dispatches it with those items' key equivalents off, so the widget gets it; when no responder uses it, the window's `keyDown:` gives it to the menu. With a text view focused, the menu is asked first only for keys text does not use: F1 to F12, except F5 alone. See [Windows and menus](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/windows-and-menus#a-key-with-no-primary-ctrl-or-alt).
* **Button roles.** A DEFAULT button's key equivalent is Return and a CANCEL button's is Esc. In an alert, every button's key equivalent is set the same way; when the default is also the cancel, Esc presses none.
* **Tab.** The window sets `setAutorecalculatesKeyViewLoop(true)`, so Tab walks views in on-screen order. A button is in that order only with Full Keyboard Access on, as macOS has it.
* **Focus.** Every primitive has `focus()` and `hasFocus()`. `hasFocus()` is true when the view, or the field editor whose delegate it is, is its window's first responder.

Window-level key mail, focus-tracking mail, right-click mail, context menus and the clipboard compare on key are not ported from the bridge-era window.

## Pointer

* **Cursor.** A view's cursor (ARROW, POINTER, TEXT, CROSSHAIR, GRAB, GRABBING, NOT_ALLOWED and the resize cursors; MOVE has none on AppKit) comes from an `NSTrackingArea` on the view and one shared local monitor. It is set only when the window's content view hit-tests the pointer to that view or something inside it, so a view under a drawer keeps its arrow.
* **Slider.** A press on an enabled slider is taken by a local event monitor, and the cell tracks it one event at a time, so the value posts from the pump on every drag step instead of waiting for AppKit's tracking loop to end.
* **Dividers.** A drag on a split view divider runs in AppKit's own loop, which event monitors do not see. The mail waits for the release: one `SplitMoved` with the last position.

## Waking the loop

The session adds a `CFFileDescriptor` on the event loop's descriptor to the main run loop, so an event for the app's own loop ends the pump's wait at once. See [Session](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/session#wake).
