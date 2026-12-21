# Changelog

What changed in this package, newest first.

### 2026-12-20

* **Version**: 0.12.0 in `PHP_GTK_VERSION` (`php_gtk.h`); `branch-alias` `dev-main` is `0.12.x-dev`. 670 / 3798 (17.6%). Shipped in tag v0.12.0 (`d51c84f`).
* **Unsigned ranges**: a `guint`, `guint32` or `unsigned int` in 0..4294967295 uses a PHP int wherever it fits; on 32-bit PHP, values above 2147483647 use exact whole floats, including `GTK_INVALID_LIST_POSITION` (4294967295). A signed `gint64` outside the PHP int range uses a float, and a `guint64` beyond the 32-bit PHP int range uses decimal digits on that platform. Source ids, list positions, spacings and the style provider priority take `int|float`; `G_TYPE_UINT` properties, signal arguments and source IDs use the same unsigned conversion, so a 32-bit PHP callback can receive an exact whole float for the upper half of the guint range. `tests/UnsignedTest.php`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface), [callouts](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/callouts)
* **CI**: builds and tests PHP `8.6` beside `8.4` and `8.5` (`ubuntu-24.04` and `macos-15` × `nts`, `zts`). The test suite moves from Pest v4 to Pest v5 (`require-dev` `pestphp/pest` `^5.0`) and runs as `XDEBUG_MODE=off php -d memory_limit=128M vendor/bin/pest --ci`, under Xvfb on Linux. Linux CI installs the build and test packages from `extra.venusian.system.apt` in `composer.json` (`xvfb`, `xauth`, `libglib2.0-bin`, the GStreamer media backend and plugins). A new `.github/workflows/apt.yml` asks `php-io-extensions/apt` to build and publish each pushed `v*` tag. [build](/docs/{{version}}/ecosystem/standalone-extensions/gtk/runbooks/build-install-test)

### 2026-12-15

* **Media**: `GtkMediaStream` getVolume / setVolume, hasAudio, isPrepared, isSeeking; `GtkMediaFile::setFile()`; `GFile::newForUri()`; `GtkMediaControls` (new, getMediaStream, setMediaStream). `GtkMediaControls::new()` before `gtk_init` is a SIGSEGV and has no refusal yet. `tests/VideoTest.php`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface), [video](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/video-and-the-media-backend)

### 2026-12-14

* **Pango**: the bundled Pango bindings (`src/Pango.c`, `stubs/Pango.stub.php`) are removed, and Pango APIs are left to ext-pango. `GtkTextView::setTabs()` / `getTabs()` and `GtkWidget::getPangoContext()`, which exposed Pango objects, are removed. `GtkLabel::setEllipsize()` takes the native `PangoEllipsizeMode` value as an int (0 to 3); the `PangoEllipsizeMode` enum is no longer declared. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-12-13

* **Backend handles**: `GdkMacosSurface::getNativeWindow()` (the NSWindow address, GTK 4.8), `GdkX11Surface::getXid()`, `GdkWaylandSurface::getWlSurface()`, `GdkX11Display::getXdisplay()` and `GdkWaylandDisplay::getWlDisplay()`, passed straight through as ints. Each class is declared only where GDK has that backend and mapped to its GType, so a window surface or display boxes as its backend's class. `config.m4` adds `gtk4-x11` and `gtk4-wayland` where pkg-config has them. `tests/NativeHandleTest.php`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface), [object model](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/object-model)
* **GtkRevealer**: `GtkRevealer` (new, getChild, setChild, getRevealChild, setRevealChild, setTransitionType, setTransitionDuration) and the `GtkRevealerTransitionType` enum. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-11-28

* **Version**: 0.11.3 in `PHP_GTK_VERSION` (`php_gtk.h`). 657 / 3798 (17.3%). Shipped in tag v0.11.3 (`93ec8e6`).

### 2026-11-27

* `GObject::fromPointer()`: the object at another extension's address, boxed with PHP's own reference; a floating reference stays floating. `GtkImage` setFromIconName. `GtkDropDown` setFactory and setListFactory (GTK binds the button's item once the drop-down is shown). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface), [object model](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/object-model)

### 2026-11-26

* `GtkFlowBox` (new, insert, append, prepend, remove, removeAll, getChildAtIndex, homogeneous, row/column spacing, min/max children per line, selection mode) with `GtkSelectionMode`, and `GtkFlowBoxChild` (new, getChild / setChild, isSelected, changed). `gtk_flow_box_child_get_index` is left unbound: on a child that left its box GTK reads a freed iter and dies (SIGSEGV); no refusal yet. New sites `gtk-initialized-flow-box` and `gtk-initialized-flow-box-child`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)
* `GtkConstraintLayout` (new, addConstraint, addGuide), `GtkConstraint::new`, `GtkConstraintGuide` (new, setNatSize, setMaxSize), enums `GtkConstraintAttribute`, `GtkConstraintRelation`, `GtkConstraintStrength`, base class `GtkLayoutManager`, interface `GtkConstraintTarget` on `GtkWidget` and `GtkConstraintGuide`; `GtkWidget` getLayoutManager / setLayoutManager. Transfer-full parameters take a reference for GTK and leave the PHP object its own. No refusal. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-11-25

* `GtkOverlay` getMeasureOverlay / setMeasureOverlay, getClipOverlay / setClipOverlay (per overlay child). `GtkWidget` getOverflow / setOverflow (`GtkOverflow`), getCanTarget / setCanTarget. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-11-24

* `GtkWidget` setCursorFromName, setTooltipText / getTooltipText (null unsets both). `GtkEntry` getHasFrame / setHasFrame, getMaxLength / setMaxLength (GTK clamps to 0..65535 and truncates the text; an int outside C `int` is a `ValueError`), getActivatesDefault / setActivatesDefault, setIconFromIconName (`GtkEntryIconPosition`). New interface `GtkEditable` (getEditable / setEditable), implemented by `GtkEntry`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-11-10

* **Version**: 0.11.2 in `PHP_GTK_VERSION` (`php_gtk.h`) and the version test. It carries the bindings logged since 0.11.1: `GtkWidget` opacity, `GtkGridView`, `GtkHeaderBar`, `GtkWindow` titlebar, `GtkToggleButton::setGroup`, `GtkOverlay`, `GtkLabel` lines, `GtkImage` setFromFile and pixel size. The README API badge is still 572 / 3798 (15.1%), unchanged from v0.11.1. Shipped in tag v0.11.2 (`1924a88`). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)
* `GtkImage` setFromFile (a file GTK cannot read shows `image-missing`), getPixelSize / setPixelSize. `GtkLabel` getLines / setLines. `GtkOverlay` (new, getChild / setChild, addOverlay, removeOverlay). New site `gtk-initialized-overlay` (the constructor before `gtk_init()` is SIGSEGV).
* `GtkGridView` (new, min/max columns, single-click activate; signal `activate`), `GtkHeaderBar` (new, packStart, packEnd, title widget, show title buttons), `GtkWindow` getTitlebar / setTitlebar, `GtkToggleButton::setGroup`. New sites `gtk-initialized-grid-view` and `gtk-initialized-header-bar`.
* `GtkWidget` `getOpacity` / `setOpacity` (`gtk_widget_get_opacity`, `gtk_widget_set_opacity`): a widget takes the opacity it is set to in GTK's 8-bit steps, and GTK clamps 3.0 to 1.0.

### 2026-10-28

* **Version**: 0.11.0 in `PHP_GTK_VERSION` (`php_gtk.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change. Built and loaded on Homebrew PHP 8.4 NTS and ZTS (364 passed, 33 skipped each, `XDEBUG_MODE=off`), the Pi on 8.4 ZTS with GTK 4.18.6 (365 passed, 32 skipped) and an x86_64 8.4 NTS box with GTK 4.14.5 / GLib 2.80.0 (356 passed, 37 skipped, 4 failed): the four assert 4.18-era GTK and GLib output — `unselectAll` returning true, the `gdk_memory_texture_new` critical text, and GLib's "requires valid UTF-8" warning.

### 2026-10-27

* `GtkImage` newFromIconName and getIconName (new site `gtk-initialized-image`: the constructor before `gtk_init()` is SIGSEGV); `GtkFileFilter` new, name (+set), addPattern; `GListStore` new (a GType name; an unregistered name is GLib's critical and null) and append; `GtkFileDialog` filters (+set); `GdkClipboard` readTextAsync and readTextFinish, getFormats; `GdkContentFormats` containMimeType (boxed, made by getFormats only). 569 / 3798. Shipped in tag v0.11.0 (`PHP_GTK_VERSION` 0.11.0). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-10-23

* `GtkPopover` new, child, autohide, position (`GtkPositionType`); `GtkMenuButton`, `GtkScrollbar`, `GtkListView`; `GtkButton` child and frame; `GtkAdjustment` new and configure; `GtkNotebook::insertPage`; `GdkSurface::getScale`; `GMenu::insertItem`; `GMenuModel::getItemAttributeValue`. New sites `gtk-initialized-popover`, `-menu-button`, `-list-view`, `-scrollbar` (each through the `gtk-initialized` check) and `menu-model-item-index` (GMenu reads its item array at the index unchecked: SIGSEGV). Shipped in tag v0.11.0 (`PHP_GTK_VERSION` 0.11.0). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-10-22

* `GtkWidget::childFocus(GtkDirectionType): bool` (`gtk_widget_child_focus`) and the `GtkDirectionType` enum. No new site. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)
* Coverage: `scripts/support.php` writes `SUPPORT.md` (every live GTK, GDK and GSK member from the GIR files, bound or not; a stub method on a subclass counts for the ancestor's member) and the README API badge; `--check` compares without the date. 525 / 3798 on GTK 4.24.1.
* `g_object_new_with_properties` (values converted as `g_object_set_property` converts them); `GtkAlertDialog` (made with it: `gtk_alert_dialog_new` is a printf and is not bound, Angel's ruling after ext-guard required its `...`), `GtkFileDialog`, `GtkFileLauncher`, `GFile` (`GLocalFile`, `GDaemonFile`, `GDummyFile` map to it), `GListStore`, `GdkClipboard`, `GdkDisplay::getClipboard`. Every async call shares `phpgtk_async_ready`. No new site. Shipped in tag v0.10.5 (`PHP_GTK_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-10-20

* `GtkWindowGroup` (`new`, `addWindow`, `removeWindow`), `GtkWindow` `getDefaultWidget` / `setDefaultWidget` / `getGroup`; `GtkShortcutController` (a `GListModel`), `GtkShortcut`, `GtkShortcutTrigger::parseString`, `GtkShortcutAction::activate`, `GtkCallbackAction` (a `GtkShortcutFunc` trampoline, released at finalize), `GtkShortcutScope`, `GtkShortcutActionFlags`. No new site. Shipped in tag v0.10.5 (`PHP_GTK_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface), [callouts](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/callouts)

### 2026-10-18

* `GtkTreeListModel` (create-func trampoline, released at finalize), `GtkTreeListRow`, `GtkTreeExpander` (`gtk-initialized-tree-expander` site), `GtkScrollInfo` (boxed, `PHPGTK_SCROLL_INFO`), `GtkColumnView::scrollTo`, `GTK_LIST_SCROLL_*`. Shipped in tag v0.10.5 (`PHP_GTK_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface), [callouts](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/callouts)

### 2026-10-17

* 1:1 with GTK, 0.10.2. GTK's own answers pass through; refusals are only the probe-backed crash guards, each a `bindings.json` site with a `tests/Probes` test; `--enable-gtk-probes` builds the switch. [errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/errors-and-threads), [build](/docs/{{version}}/ecosystem/standalone-extensions/gtk/runbooks/build-install-test)
* Native shapes: out-parameters by reference with the gboolean returned (`computePoint`, `computeBounds`, `getPosition`, `getSurfaceTransform`, `getSelectionBounds`, `getIterAtLine*`, `getLineYrange`, `getPointingTo`); GObject interfaces (`GAction`, `GActionMap`, `GActionGroup`, `GListModel`, `GtkSelectionModel`, `GdkPaintable`, `GtkStyleProvider`, `GtkNative`, `GtkRoot`), native-only; graphene and `GdkRectangle` structs; `GBytes`; `getText` over iters; native NULL as null. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface), [object model](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/object-model)
* Removed: `gtk_media_backend_available()` (`GtkMediaFile::new()->typeName()`), `GtkWidget::getSurface` (on `GtkNative`). [video](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/video-and-the-media-backend), [layout](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/layout-and-styling)
* Glue forwards only: one PHP → GValue converter for handler returns, emit and set_property; GtkTextIter, GBytes and GParamSpec signal arguments as objects; a callback dispatched off its owner thread is dropped; `GtkUriLauncher::launch` takes a null callback. [callouts](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/callouts)

### 2026-10-16

* `GtkPaned` and `GtkNotebook` (compare-app split and tabs, C2). 0.10.2. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)
* Builds against a PHP whose ext/sockets is shared (Debian and Ubuntu packages leave HAVE_SOCKETS out of php_config.h). 0.10.2.

### 2026-10-14

* GtkTextIter (a copied boxed kind), GtkTextMark, GtkTextTag, GtkTextTagTable, GtkAdjustment; buffer tags, iters, selection and insert mark; text view monospace, cursor visibility and line y-range; scrolled-window adjustments; g_object_set_property (compare-app text panes, C1). Shipped in tag v0.10.1 (`PHP_GTK_VERSION` 0.10.1). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)
* g_signal_emit_by_name refuses an int that does not fit its parameter's C type, through the same check g_object_set_property uses (C1 final review). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-10-10

* GtkLinkButton, GtkLabel markup and current URI, GCancellable, GAsyncResult, GtkUriLauncher (ext-gtk's first ready callback); GdkGLContext::realize frees its GError (toolkit links). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)
* `GtkWindow::getFocus`, `GtkWidget::grabFocus`/`hasFocus` for the Edit menu and Mac text keys (HumanInput slice 29). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-10-09

* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkPopover and GtkPopoverMenu with their own setParent / unparent (popovers only; GtkWidget still has no unparent), GtkGesture::setState and GtkEventSequenceState. For context menus (HumanInput slice 27).
* `extra.venusian.system` in composer.json: the apt packages `venusian build` installs to compile the extension, the run-time packages a `.deb` carrying it depends on or recommends beyond what `dpkg-shlibdeps` sees, and the Homebrew packages for a dev install.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): g_set_prgname / g_get_prgname: GTK's X11 WM_CLASS follows the program name.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): event controllers for HumanInput's gtk engine. GtkEventController and its key, motion, scroll and focus controllers; GtkGesture, GtkGestureSingle, GtkGestureClick; GtkWidget add/removeController; gdk_keyval_to_unicode and gdk_keyval_to_lower; GtkPropagationPhase and GdkScrollUnit; the scroll-flag and modifier-mask constants. Signals hand keyvals, keycodes and modifier state over as ints.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkEventController::getCurrentEvent(), GdkEvent and GdkScrollEvent; on GTK 4.20+ GdkScrollEvent::getRelativeDirection() and GdkScrollRelativeDirection, so a reader can undo natural scrolling. SurfaceTest skips stub blocks the running GTK is older than.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkEventControllerLegacy; GdkEvent getEventType/getPosition/getPointerEmulated, GdkButtonEvent, GdkTouchEvent, GdkEventType; GtkIMContext and GtkIMMulticontext; GtkWidget::computePoint, GtkWindow::getSurfaceTransform. Signal GdkEvent arguments arrive as GdkEvent objects.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkWidget::pick and GTK_PICK_*; GdkEvent::getModifierState; GtkGestureSingle touch_only; GtkGestureLongPress. For right-click mail (HumanInput slice 26).
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkSettings::getDefault and g_object_get_property, so a reader takes gtk-long-press-time and gtk-dnd-drag-threshold from GTK.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GdkDisplay::sync. GTK 4.18's Wayland input method binds its text-input on a round trip after the display's first use of it; a context focused before then stays GTK's focus past its finalize and the next focused window crashes. The IM test focuses with no client widget. Suite 165 + 5 skipped on Homebrew PHP 8.4 NTS and ZTS, 167 + 1 on the Pi.

### 2026-10-06

* `GdkDmabufTextureBuilder::build()` takes a destroy callback (GTK's destroy notify); `GdkDmabufFormats` from `GdkDisplay::getDmabufFormats()`; `GtkWidget::getDisplay()`. Suite 145 + 5 skipped on Homebrew PHP 8.4 NTS and ZTS, 150 on the Pi. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)
* `GdkDmabufTextureBuilder` (Linux, GTK 4.14+): a texture over a dmabuf, the fd borrowed. `SurfaceTest` skips Linux-only stub blocks elsewhere. Suite 142 + 4 skipped on Homebrew PHP 8.4 NTS and ZTS, 146 on the Pi. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)
* GL views: `GtkGLArea` and `GdkGLContext` with `GdkGLAPI`; the `render` signal hands PHP the area and its context, the context current and the area's framebuffer bound. Suite 143 on Homebrew PHP 8.4 NTS and ZTS (1 skipped there) and on the Pi. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-10-04

* Extension version is 0.10.1. Memory textures from an address: `GdkMemoryTexture::new()` takes `string|int` bytes, an address trusted to hold the rows the width, height and stride name. New `GdkMemoryTextureBuilder` (GTK 4.16+, compiled only when headers are 4.16+): fluent setters, `setBytes` from a string or an address with a byte count, `setUpdateRegion` of `[x, y, width, height]` rects, `build(): ?GdkTexture` (null when unset). [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-10-03

* Pixels from bytes: `GdkTexture`, `GdkMemoryTexture::new()`, `GdkMemoryFormat`; `GtkPicture` set_paintable and can_shrink; `GtkWidget::getScaleFactor()`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface)

### 2026-10-02

* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): widget alignment, sizing, margins, CSS classes; GtkBox ordering; GtkGrid, GtkFixed; GtkCssProvider, GdkDisplay, style-context functions; GdkSurface. New concept [layout and styling](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/layout-and-styling).
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkLabel, GtkButton, GtkCheckButton, GtkSwitch, GtkToggleButton, GtkEntry/GtkEntryBuffer, GtkTextView/GtkTextBuffer, GtkScale, GtkWidget activate.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkDropDown, GtkStringList, GtkStringObject, GtkCalendar, GDateTime (new boxed kind, [object model](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/object-model)), GtkProgressBar, GtkSpinner, GtkPicture, GtkSeparator, GtkScrolledWindow.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkColumnView, GtkColumnViewColumn, GtkSignalListItemFactory, GtkListItem, GtkSingleSelection; (transfer full) arguments in [object model](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/object-model).
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkMediaStream, GtkMediaFile, GtkVideo, `gtk_media_backend_available()`; installers check or warn about the media backend. New concept [video and the media backend](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/video-and-the-media-backend).
* Review fixes: `gtk_widget_unparent` dropped; entry and text buffer lengths and UTF-8, scale ranges, list positions, native int ranges, child parents and column membership refused before GTK asserts; GTK floor raised to 4.12 for `gtk_css_provider_load_from_string`.

### 2026-10-01

* Runbook [adding a binding](/docs/{{version}}/ecosystem/standalone-extensions/gtk/runbooks/adding-a-binding).
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkWidget, GtkWindow, GtkApplicationWindow, GtkAboutDialog, GtkBox, GtkPopoverMenuBar, GMenuModel/GMenu/GMenuItem, GSimpleAction/GSimpleActionGroup, GVariant, GtkOrientation, GtkApplication window and menubar calls. [Object model](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/object-model): GVariant kind and constructor ownership.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GtkWidget get_realized/get_mapped. [Errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/errors-and-threads): widget constructors refuse an uninitialised GTK.
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface): GApplication GActionMap/GActionGroup calls (the "app" actions).

### 2026-09-30

* Bundle created with ext-gtk 0.10.0: [surface](/docs/{{version}}/ecosystem/standalone-extensions/gtk/guide/binding-surface), [object model](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/object-model), [callouts](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/callouts), [errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/gtk/architecture/errors-and-threads), [build](/docs/{{version}}/ecosystem/standalone-extensions/gtk/runbooks/build-install-test).
