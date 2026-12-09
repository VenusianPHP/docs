# Primitives

The AppKit class behind each of Topside's `TK*` views and containers, the native widget each one is, and how layout, look, enabled state and animation behave on AppKit.

## Classes

Each primitive extends Topside's class and fills in its hooks; the driver's `$primitives` map pairs them. Fonts and alignment of what shows text are in the `AppkitText` concern, shared native work in `AppkitNative`, and what column and row share in `AppkitStackChildren`.

| Class | Native |
|---|---|
| `AppkitColumn`, `AppkitRow` | `NSStackView` with spacing and edge insets. A child's alignment is constraints, its fill is hugging priority and the distribution, re-settled when a child is shown or hidden. |
| `AppkitFixed` | Plain `NSView`: children framed with `setFrame`, top-left based against the unflipped view, framed again when it resizes. It is the larger of its frame and its minimum, and its floor covers every frame. |
| `AppkitFlow` | Plain `NSView`, children side by side at their fitting size, wrapping where its width runs out. See [Flow](#flow). |
| `AppkitLabel` | `NSTextField::labelWithString`, left-aligned at build; a null colour restores the colour read at build; text runs as an attributed string (see [Label runs](#label-runs)). |
| `AppkitButton` | `NSButton` with an `ObjCTarget` (held weakly) that reports the click. It is in the Tab order only with Full Keyboard Access on, as macOS does. Style, colour, icon and role are under [Look and layout settings](#look-and-layout-settings). |
| `AppkitCheckbox` | `NSButton::checkboxWithTitleTargetAction`; its action (the user's toggle only) reports the new state. |
| `AppkitToggle` | `NSSwitch`; its action reports the new state. |
| `AppkitDropdown` | Pop-up `NSPopUpButton`, options added as menu items so repeated titles stay separate; its action reports the chosen index. An option's icon is its item's image (`AppkitIcon`: the file at a symbol's size, else the SF Symbol). Icon-only is borderless with `IMAGE_ONLY`: the cell draws the selected item's image on the face, with AppKit's arrow beside it (measured 44 x 13 points with a symbol; 105 x 25 bordered with titles). Off, the position AppKit gave at build comes back (`NO_IMAGE`). |
| `AppkitTextInput` | `NSTextField`, `NSSecureTextField` or `NSSearchField` (search), at least 120 wide. Return is the delegate's `insertNewline:`; the action also fires when editing ends. |
| `AppkitComboBox` | `NSComboBox`, completions in `Support/AppkitCompletionList` (a child window that never becomes key); typed text deselects the option. |
| `AppkitDatepicker` | `NSDatePicker`, field and stepper, with no calendar popup (ext-appkit has no `NSPopover`). |
| `AppkitLink` | A label with `NSLinkAttributeName`, selectable; not selectable while disabled. |
| `AppkitSeparator` | `NSBox` separator, one point. |
| `AppkitProgressBar` | `NSProgressIndicator` bar; at least 120 wide at priority 490, over the stack's pull to zero. |
| `AppkitSpinner` | Spinning `NSProgressIndicator`, not drawn while stopped. |
| `AppkitSlider` | Continuous `NSSlider`; 120 wide as the progress bar is. It tracks a press one event at a time (see [Slider](#slider)). |
| `AppkitToggleButton` | Push-on, push-off `NSButton`. |
| `AppkitSegmentedControl` | `NSSegmentedControl`, select-one. |
| `AppkitImage` | Layer-backed view (an `NSImageView` cannot cover); natural size at priority 485, with a FIT height set again as the width changes. PNG and SVG show; another file is refused. |
| `AppkitScrollView` | `NSScrollView`. A scroll is the clip view's bounds changing (`NSViewBoundsDidChangeNotification`), the position being its bounds against the document's frame, both in the clip view's coordinates (a clip view that is not flipped counts from the bottom). The document is pinned to the clip view's top, at least its size along what scrolls. |
| `AppkitTabView` | `NSTabView`, pages pinned inside their items; kept at least strip and largest page at priority 488. A disabled one refuses the click in `shouldSelectTabViewItem`. |
| `AppkitSplitView` | `NSSplitView`. The divider is a width or height constraint at 489, because under Auto Layout `setPositionOfDividerAtIndex` lasts only until the next layout; it is updated through a drag. |
| `AppkitGrid` | `NSGridView` in a plain view, built again when cells change (merged cells cannot be unmerged). A FILL child hugs at 250, or 1 where its line expands. |
| `AppkitTable` | Cell-based `NSTableView` in a scroll view (the `ScrollsInside` concern: focus and least size). |
| `AppkitTextArea` | `NSTextView` on TextKit 1 in its scroll view; styles as storage attributes. |
| `AppkitListView` | View-based `NSTableView`; Return and double click activate. |
| `AppkitCollectionView` | `NSCollectionView` with a flow layout; a click activates. |
| `AppkitTree` | `NSOutlineView`. Descendants that AppKit closes and reopens with their ancestor are told apart from the user's. |
| `AppkitWebView` | `WKWebView` (`initWithFrameConfiguration`, a fresh `WKWebViewConfiguration`). See [Web view](#web-view). |
| `AppkitVideo` | The view of a player from the video manager's driver. See [Video](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/video). |
| `AppkitOverlay` | Layer-backed plain `NSView`, children as subviews in order (the first at the back). Each child is placed on both axes by its Align, or FILL where it fills, inside padding and margin. See [Overlay](#overlay). |

Mail follows one rule across them: what the user does posts Topside's mail, and what code does (setting a value, a selection, a position) posts nothing. A disabled primitive posts nothing, and a removed primitive posts nothing.

## Enabled state

Topside's `TKPrimitive::setEnabled()` stores each primitive's own flag and calls `applyEnabled()` on that primitive only. GTK, Qt and Raven pass a disabled container down to what is inside it themselves. AppKit cannot: `NSView` (and so `NSStackView`) has no enabled state, and only `NSControl` does. So the package carries a container's disabled state down itself, with two traits (traits, not base classes, because every AppKit primitive already extends its Topside class):

| Trait | Used by | Does |
|---|---|---|
| `TakesInputFromAbove` | An AppKit primitive that is not a container | `applyEnabled()` calls `applyNativeEnabled($this->takesInput())`: false when it or any container above it is disabled. A control implements the hook as `NSControl::setEnabled()`. |
| `CarriesEnabledDown` | An AppKit container | `applyEnabled()` asks each child that is enabled itself to work its state out again (a child disabled itself stays so, with everything inside it). `adopt()` does the same for a child added while a container above is disabled. |

A disabled column disables the buttons in it, and in a fixed inside it, refuses `focus()` inside it, and leaves other primitives alone. A button added later starts disabled. Re-enabling restores each to its own flag. A disabled video loses its controls (see [Video](/docs/{{version}}/ecosystem/framework-surface-modules/venusian-appkit/guide/video)).

## Look and layout settings

Topside's optional hooks are overridden only where AppKit shows the setting itself. The rest stay empty, and the getter still answers what was set.

| Setting | What AppKit shows |
|---|---|
| Padding (column, row, tab page) | Per side: `NSStackView` edge insets along the axis, the constants of each child's constraints across it. `applyPadding()` sets both again live. |
| Padding (grid) | Per side: the constants pinning the `NSGridView` inside its plain view. |
| Margin in a column or row | Across the axis: added to the padding in the child's constraints (CENTER centres in the room the two sides leave). Between shown children: `setCustomSpacingAfterView` is the spacing plus the margins facing each other. Before the first and after the last shown child: added to the padding in the edge insets. Recomputed on attach, detach, show, hide, reorder, spacing and padding. Left and right are leading and trailing in a left-to-right layout. |
| Margin of a tab page | The constants of the page's pins inside its item's view (`PinsInMargin`, none while the page is hidden); the tab view's least size counts it. |
| Margin in a scroll view | The constants of the content's pins inside a holder `NSView` that is the document (`PinsInMargin`, none while the content is hidden), the holder pinned to the clip view as the content was. Not `NSScrollView`'s content insets, which inset the scrollers too. |
| Margin of a split pane | The constants of the child's pins inside the pane's holder `NSView` (`PinsInMargin`, none while the child is hidden); the holder is hidden while the child is. The divider's constraint is on the first pane. |
| Tooltip | `NSView::setToolTip`. |
| Border | The layer's `borderWidth` and `borderColor`, inside the bounds. A null colour is `NSColor::separatorColor`, the system line colour, resolved when the border is set (a layer keeps a CGColor, which does not follow a later appearance change). Width 0 takes it away. |
| Cursor | `AppkitPointer`: an `NSTrackingArea` (cursor update, enter and exit, visible rect, active app) owned by the view, and one shared local monitor. A cursor update or enter with the pointer inside sets the `NSCursor`; the update on leaving goes to AppKit, which shows its arrow again. ARROW arrow, POINTER pointing hand, TEXT I-beam, CROSSHAIR crosshair, GRAB open hand, GRABBING closed hand, NOT_ALLOWED operation-not-allowed, RESIZE_HORIZONTAL and RESIZE_VERTICAL resize left-right and up-down, RESIZE_NWSE and RESIZE_NESW the diagonal frame-resize cursors. A text field shows a cursor set on it while not editing. |
| Button padding | `AppkitButton::refit()`: width and height constraints equal to `intrinsicContentSize` plus left+right and top+bottom, at priority 800 (over a stack's 750 hugging, under a required constraint). Made again after every title rebuild and after icon and icon position; `Insets::none()` removes them. `NSButton` has no per-side content insets and its cell centres the title in the frame, so uneven left and right (or top and bottom) padding comes out as an even split of the total: padding of 4 and 28 gave the same 32-wide growth as 16 and 16. While padded the button also sets `imageHugsTitle`, so title and icon are one centred group; unpadded it stays off, as AppKit's own button does. |
| Button style | DEFAULT is bordered. HELP is bordered with `NSBezelStyle::HELP_BUTTON`, AppKit's round "?" (20 x 20 whatever the title, which it does not draw). BORDERLESS and LINK use `setBordered(false)`, with no bezel inset, so `size()` is the title and icon. LINK's title is in `NSColor::linkColor`, and its pointing hand comes through the cursor. |
| Button text colour | An attributed title with `NSForegroundColorAttributeName`, the button's font and alignment, plus `contentTintColor` (which colours a symbol icon too). No colour writes the plain title again. Every label, style, font, colour and alignment change writes the title, so `setTitle` never drops the colour. |
| Button font, alignment | `NSControl::setFont`, `setAlignment`. |
| Button icon | `NSImage::initWithContentsOfFile` (a file wins when AppKit reads it), else `imageWithSystemSymbolNameAccessibilityDescription`. `IMAGE_LEADING`; none is `NO_IMAGE`. AppKit draws a symbol at the button's font but a file at its own size, so a file gets the size a symbol has: a 16-point box at `NSFont::systemFontSize()`, in proportion to the button's font, on its longer side, the shape kept, and again on a font change (72 x 72 becomes 16 x 16, 72 x 36 becomes 16 x 8). |
| Button icon position | `IMAGE_TRAILING` for TRAILING, `IMAGE_LEADING` otherwise. The same choice holds through new labels, colours and symbols. |
| Button role | Key equivalent: DEFAULT is Return (AppKit draws it as the default button), CANCEL is Esc, none is empty. |
| Search field | `NSSearchField::initWithFrame`, the same delegate as the plain field. With a minimum height of at least the large control's (30; regular is 22) it is `NSControlSize::LARGE`, else REGULAR. The bezel fills a taller frame and the text stays centred. |
| Borderless search field | Keeps its bezel, which is its rounded fill, and loses the focus ring (`NSFocusRingType::NONE`); false puts the ring back. |
| Borderless field (plain or secret) | `setBordered(false)`, `setBezeled(false)`, no background drawn, `NSFocusRingType::NONE`. False puts back the bezel (or border) it was built with, its ring and its background. |
| Field background | A plain field with its frame: its own `backgroundColor` (square). A borderless field, and any search field (`NSSearchField` draws no `backgroundColor`): the layer's background, which the corner radius rounds. It moves between the two when borderless changes. |
| Read-only field | `setEditable(false)`; the text is still selectable. |
| Opacity | `alphaValue`. |
| Background, corners | On the view's layer; see [Corners and clip](#corners-and-clip). |
| Minimum size | `>=` constraints. `size()` is the frame. |

Left unshown on AppKit:

| Setting | Why |
|---|---|
| `Cursor::MOVE` | AppKit has no move cursor. |
| Margin in a grid | `NSGridView`'s own space is a whole row's or column's padding, which moves every cell in that line. |
| Margin of the window's content | The window's content column has no container to keep it. |
| A frameless search field | Without its bezel the field editor covers the whole field, so the text runs under the magnifier and sits at the top of a taller field. A search field keeps its bezel. |
| A plain borderless field taller than its text | `NSTextField` draws its text at the top and has no vertical alignment. A row that centres the field at its natural height does it. |
| Text input maximum length | An `NSTextField` takes a limit only through a formatter, and no `NSFormatter` is bound. |
| Link text colour | AppKit draws a link in its own link colour over `NSForegroundColorAttributeName`, and the field editor's `linkTextAttributes` are not bound. |
| A move (`MOVE_*`) outside an overlay | See [Moves](#moves). |

## Maximum size

* `applyMaxSize()` sets required `width <=` and `height <=` constraints on the view (0 means none that way). A child of a fixed has its frame capped instead.
* In a column or row (across the axis) and in an overlay (each axis), a child with a maximum that wants its room there (it fills, or is FILL-aligned) is placed by its Align with FILL read as START, plus a pull at 700 toward the room's length (above the 480 pull to zero, below hugging and compression at 750 and the required ceiling). It is as wide as the room up to its maximum, then at its side, or centred when CENTER. A 768-max filling CENTER column in a 1168-point room is 768 wide and centred; in a 568 room it is 568; END sits at the trailing side, FILL at the leading.

## Homogeneous columns and rows

* `applyHomogeneous()` sets the stack's distribution to `FILL_EQUALLY` and ties every shown child to the first along the axis at 999. `FILL_EQUALLY` alone did not hold: its own ties gave way to a wrapping label's compression resistance (490) and a view's pull to zero (480). Off, the distribution follows the fillers again (FILL with ties at 200, or GRAVITY_AREAS) and each child has its own length.
* It composes with the rest of the stack: margins and custom spacing stay between the equal children, a hidden child is out of the arrangement and shares nothing, and placement across the axis is unchanged.
* Two filling cards in a 968-point row, one with a long wrapping label, are 478 and 478 (902 and 54 when off). A column of a four-line and a one-line child gives both 76 high (76 and 28 when off).

## Label runs

* `applyWrap()` and `applyTruncate()` set one line mode from both. Truncating is `TRUNCATING_TAIL`, one line, with horizontal compression resistance 490 (below a window's 500, as wrapping has), so a long text is cut at the width the label is given. It wins over wrapping, and ending it gives the wrap back. The label's frame reaches 2 points past its alignment rect each side, as a text field's does.
* `applyRuns()` builds an `NSMutableAttributedString` of the joined text in the field's font and text colour, then per run, over its range in UTF-16 units (an emoji outside the BMP is 2), the field's font with the bold and/or italic trait (`NSFontManager convertFont:toHaveTrait:`) and its colour. No paragraph style is written, so the field's own alignment and line breaking still apply.
* The field's font, colour and alignment setters rewrite the whole attributed string, so with runs each change sets the field and then writes the runs again: a new font keeps the bold run bold at the new size, and a new colour reaches the plain runs and not a coloured one. `setText()` is the field's plain string again.
* A colour emoji draws in its own colours whatever the run's colour.

## FIT pictures

A FIT picture's natural height is `heightAnchor = widthAnchor × h/w` (`constraintEqualToAnchorMultiplier`) at 485, beside its natural width, so the height follows the width in the same layout pass. FILL, CENTER and STRETCH keep the picture's size in points (a 400 × 200 pixel PNG at 96 dpi is 300 × 150 points). `AppkitImage` always clips, because a covering picture is larger than its view.

## Overlay

* **Z-order** is subview order: AppKit draws later subviews above. `moveTo()` adds the moved child and every child after it again with `addSubview:`, so each is above those before it. A child on top takes the click wherever it covers.
* **Sizing**: a child sizes the overlay through its placement constraints, as a child sizes a stack across its axis. A child that fills both ways is held to the four edges with its compression resistance at 1, and an `AppkitImage` there drops its 485 natural-size constraints, so it never sizes the overlay: a 3200 × 2000 picture in an overlay with `minSize(0, 320)` leaves it 320 high. Topside's `expands()` leaves such a child out, so the overlay keeps its height in a column with spare room.
* **Hidden children** have no constraints while hidden, so they size nothing, and they are placed again when shown.
* `ImageScaling::FILL` in an overlay covers and crops.

## Flow

AppKit has no wrapping container for plain views (`NSStackView` does not wrap), so `AppkitFlow` places its children itself. Each child's leading and top edges are constraints to the flow's, and their constants are its place: the child's `fittingSize()`, its margin, the spacing and the padding, children in display order. A child that would pass the right padding starts the next line at the left padding, and a child wider than the room has a line to itself. A hidden child has no place and takes no room.

The flow's own constraints are a width floor at the widest box and the padding (no child is cut), a pull to one line of everything at priority 485 (above a column's pull to zero, 480; below a window's size-stay-put, 500), and a height floor at the lines' height, so a column holding it grows as it wraps. The places are worked out again on attach, detach, reorder, spacing, padding, a child's margin, minimum size or visibility, and from the frame-change notification of the flow (its width decides the lines) and of each child. AppKit does not lay out again a change made in a layout pass, so that lining up runs on a zero-delay `NSTimer`, one at a time.

## A view reports its size

`applyWatchSize()` is in `AppkitNative`, so every primitive has it. On, it sets `setPostsFrameChangedNotifications(true)` and adds an `NSNotificationCenter` observer of `NSViewFrameDidChangeNotification` for that view, whose block reports the size (`ViewResized`; Topside keeps the last size and skips repeats and a 0 side). Off, and at `releaseNative()`, the observer is removed.

## Corners and clip

* `applyCorners()`: the layer's `cornerRadius` is the largest radius, and `maskedCorners` the corners with a radius (all four when uniform). Core Animation takes one radius, so corners with different non-zero radii are all rounded with the largest. The mask follows the view's geometry: in an unflipped view (plain view, overlay, column, row) the top corners are MaxY, and in a flipped one (label, button, text input, slider, scroll view, tab view, text area) MinY.
* `applyClip()` sets the view's `clipsToBounds`, which the layer's `masksToBounds` follows. AppKit turns `clipsToBounds` on for an `NSView` or `NSStackView` once its layer has a corner radius (not for an `NSTextField`), so every layer change sets it again from `clip()`: an unclipped column stays unclipped after its corners are set.

## Clickable groups

* `applyClickable()` (every group, in `AppkitNative`) adds an `NSClickGestureRecognizer` on the group's view: primary button, one click, `delaysPrimaryMouseButtonEvents` off, with an `ObjCTarget` the primitive keeps. Off, and at release, it is removed. Its action reads `locationInView:` and reports the click with x and y from the top-left (an unflipped view's y is its height less AppKit's).
* A click on the group, or on a label or image in it, is the group's. A button in it keeps its click (`ButtonClicked` only), and a text field takes its own (nothing posted). A clickable group inside a clickable group takes the click alone. A disabled group posts nothing.

## Moves

* `MOVE_RIGHT`, `MOVE_LEFT`, `MOVE_TOP` and `MOVE_BOTTOM` play only for a child of an overlay. While the move runs the overlay holds the child: placed even while hidden, its constraint constants offset by the move.
* Appearing: the child is shown at full opacity, placed, laid out, and offset one own width or height toward the edge. One frame later an `NSAnimationContext` group (duration in seconds, `allowsImplicitAnimation`, a `CAMediaTimingFunction` from Topside's `curve(true)`: `MOVE_IN_CURVE` [0.22, 1, 0.36, 1], easeOutQuint) sets the offsets to 0 and AppKit animates the frames. Disappearing uses `curve(false)` (`MOVE_OUT_CURVE` [0.64, 0, 0.78, 0], easeInQuint, the same motion backwards), then hides the child. There is no fade either way. A new `setVisible()` mid-move stops the move and places the child, then plays from there.
* A primitive added while its window is on screen and built visible plays the same path.
* A move anywhere else (column, row, grid, fixed, scroll view, tab view, split view) shows or hides the view at once: the container positions the view itself, and an offset frame would be put back by the next layout pass.
* The fade goes through `NSAnimationContext`, landing on a one-shot `NSTimer`. The 24-point slide is skipped, because an `NSStackView` positions its arranged views itself.

A cursor is set on a view only when the window's content view hit-tests the pointer to that view or something inside it, so a page's pointing hand does not show through a drawer above it.

## Slider

`AppkitSlider` takes a left press itself from a local event monitor, where the press lands on the slider and the slider is enabled, and has the cell track it: `startTrackingAt:inView:` on the press, `continueTracking:at:inView:` on each drag, and `stopTracking:at:inView:mouseIsUp:` on the release. AppKit's tracking loop never starts, so every drag event comes back to the pump and the value is posted from there, as Qt, GTK and Raven do. The cell moves the value and sends no action, so the slider posts it after each step. A press on the bar away from the knob moves the value there. A slider accepts the first click: a press in a window that is not key activates the app and makes the window key first.

A drag on a split view divider is AppKit's own loop: the mouse-down's `sendEvent:` returns at release, and event monitors see none of it. The primitive hears the drag and keeps its value, but the mail waits for release, so one `SplitMoved` posts with the last position. Resizing the window holds the pump the same way.

## Web view

* `AppkitWebView` holds an `ObjCDelegate('WKNavigationDelegate')` strongly (WebKit's delegate is weak); its closures hold the primitive through a `WeakReference`. `didFinishNavigation:` posts `WebViewLoaded`; `didFailNavigation:withError:` and `didFailProvisionalNavigation:withError:` post `WebViewFailed` with `NSError::localizedDescription`. The URL in the mail is the view's own, else the last one asked for.
* `load` calls `loadRequest`, `loadHtml` calls `loadHTMLStringBaseURL` (the base URL is null when none), and there are `reload` and `stopLoading`. `releaseNative()` clears the delegate first, then calls `stopLoading()`, so a removed view posts nothing.
* `url()`, `title()` (`''` is null) and `isLoading()` are read from the view, live. `supported()` is true.
* A `WKWebView` has no intrinsic size: in a column it is as high as the room gives it, and 0 in an unconstrained one, so give it a `minSize()`.
* Embeds that check the page's origin (YouTube's player answered "Error 153" to a page without one) work through `loadHtml()` with a base URL: the iframe sees that origin.
* `reload()` of a `loadHtml()` page reloads its base URL, as WebKit does, not the HTML.

## Notes

* A stack pulls its edges in to its children at hugging 740, just under a child's own 750, so a START or END child keeps its natural size across the axis.
* `nativeFocus()` reads the first responder back, because the return value of `makeFirstResponder` is not reliable. `hasFocus()` is true when the view, or the field editor whose delegate it is, is its window's first responder.
* The line round a bezeled `NSSearchField` on a machine with macOS's Increase Contrast setting on comes from that setting, not from the package, and nothing is done about it here.
