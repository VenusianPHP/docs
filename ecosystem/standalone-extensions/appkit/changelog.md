# Changelog

What changed in this package, newest first.

### 2026-12-20

* **0.12.1**: 0.12.1 in `PHP_APPKIT_VERSION` (`php_appkit.h`). CI builds and tests on macOS Sequoia (`macos-15`) and Tahoe (`macos-26`), PHP 8.4, 8.5 and 8.6, NTS and ZTS, and now runs the Pest suite (`composer install`, then `vendor/bin/pest --ci`). The font descriptor, Display P3 and gesture tests were adjusted for the two macOS versions. Shipped in tag v0.12.1 (`58f75e4`). No API or behaviour change.
* **Version**: 0.12.0 in `PHP_APPKIT_VERSION` (`php_appkit.h`); `branch-alias` `dev-main` is `0.12.x-dev`. Builds on PHP 8.6: `offsetof` in place of `XtOffsetOf`, which PHP 8.6 removed. CI builds and runs the suite on PHP 8.4, 8.5 and 8.6, NTS and ZTS; the suite moves to Pest 5, since Pest 4 does not install on PHP 8.6. A pushed `v*` tag asks the Homebrew tap to build and publish that version (`.github/workflows/brew.yml`); the tap's formula installs `appkit.so` alone, in its keg, with no headers. The suite no longer assumes `install-macos.sh`. The run-loop tests use dedicated run-loop modes, so AppKit's default-mode sources cannot affect CFRunLoop results. Shipped in tag v0.12.0 (`c1835bd`). No API or behaviour change.

### 2026-12-17

* **A layer's geometry and Core Animation transactions**: `CALayer::removeFromSuperlayer()`, `bounds()`, `frame()`, `setFrame()`, `autoresizingMask()` and `setAutoresizingMask()` with the `CAAutoresizingMask` enum, and `CATransaction::begin()` and `commit()`, each 1:1. A `CAMetalLayer` joined to a view's backing layer this way follows the host's size through its autoresizing mask. Neither class carries the main-thread gate. Shipped in tag v0.12.0. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface), [errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/errors-and-threads)

### 2026-12-14

* **Terminate reply**: the `NSApplicationTerminateReply` enum (`CANCEL`, `NOW`, `LATER`). An `ObjCDelegate` for `NSApplicationDelegate` answers `applicationShouldTerminate:` with its `->value`; the glue writes the integer as the reply. With no delegate, `terminate:` (Cmd+Q, the Dock's Quit) ends the process at once: PHP's shutdown functions do not run. Shipped in tag v0.12.0. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-12-13

* **Core Text frame size and drawing, and a font's own descriptor**: `CTFramesetter::suggestFrameSizeWithConstraints()`, `CTFrame::draw()`, `CTFont::copyFontDescriptor()` and `CGDataProvider::createWithURL()`, each 1:1. `suggestFrameSizeWithConstraints()` returns the `NSSize` and gives the range that fit back by reference as a `CFRange`. A variable font file's default face is reached as `CGDataProvider::createWithURL()` → `CGFont::createWithDataProvider()` → `CTFont::createWithGraphicsFont()` → `copyFontDescriptor()`: `CTFontManagerCreateFontDescriptorsFromURL()` lists such a file's named instances only. Shipped in tag v0.12.0. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* **Core Text frames**: `CTFramesetter` (`createWithAttributedString()`, `createFrame()`) and `CTFrame::getLineOrigins()`, each 1:1. `getLineOrigins()` answers one `NSPoint` per line in the range that exists and none past the last line. A negative length is refused at site `ctframe-line-origins-negative-length` (ValueError): Core Text reads it as a huge count and writes past the buffer. `bindings.json` typemaps `CGPoint` to `array`, for the origins list. Shipped in tag v0.12.0. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface), [errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/errors-and-threads)
* **Core Text**: `CTFontManagerCreateFontDescriptorsFromURL()`, `CTFontDescriptor`, `CTFont::createWithFontDescriptor()`, `CTLine` (`createWithAttributedString()`, `getTypographicBounds()`, `getGlyphCount()`, `draw()`), `CGContext::setTextMatrix()`, `setTextPosition()` and `setTextDrawingMode()` with the `CGTextDrawingMode` enum, and the constant `kCTForegroundColorFromContextAttributeName`, each 1:1. An attributes array now takes a `CFType` value as well as an `NSObject` (a `CTFont` under `NSFontAttributeName`); the colour attributes still refuse anything but an `NSColor`. `bindings.json` typemaps `CFURLRef` to `NSURL` and `CFAttributedStringRef` to `NSAttributedString`. Shipped in tag v0.12.0. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-12-12

* **Image representations**: `NSImageRep::imageRepWithContentsOfFile()`, `pixelsWide()`, `pixelsHigh()` and `NSBitmapImageRep::CGImage()`, each 1:1, both classes mapped. Also `vDSP_mmovD()`. SUPPORT.md: 866 / 7210 (12.0%). Shipped in tag v0.12.0. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-12-11

* **Core Graphics expansion**: paths, gradients, clipping, stroking and transforms on `CGContext`: `clipToRects()`, `clip()`, `eoClip()`, `clipToMask()`, `concatCTM()`, `setAlpha()`, `drawTiledImage()`, `setRGBStrokeColor()`, `setLineWidth()`, `setLineCap()` (`CGLineCap`), `setLineJoin()` (`CGLineJoin`), `setMiterLimit()`, `setLineDash()`, `addPath()`, `fillPath()`, `eoFillPath()`, `strokePath()`, `replacePathWithStrokedPath()`, `clearRect()`, `flush()`, `drawLinearGradient()`, `drawRadialGradient()`, `beginTransparencyLayer()` and `endTransparencyLayer()`; `CGBitmapContext::createImage()`; the new classes `CGPath`, `CGGradient` and `CGFont`, the `CGAffineTransform` value class, and the constants `kCGGradientDrawsBeforeStartLocation` and `kCGGradientDrawsAfterEndLocation`; the vDSP functions `vDSP_vfltu16()` and `vDSP_vfixu16()`. `config.m4` links CoreText and Accelerate. Also `NSCollectionView::setSelectionIndexPaths(array $indexPaths)` (`[NSIndexPath]` as an NSSet). Shipped in tag v0.12.0. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-12-02

* Core Graphics drawing: `CGContext::setRGBFillColor(float $red, float $green, float $blue, float $alpha)` (CGContextSetRGBFillColor, generic RGB space, each component 0 to 1) and `CGContext::fillRect(NSRect $rect)` (CGContextFillRect, `$rect` painted with the fill color, in the context's user space). `CGBitmapContext::getData(): int` (CGBitmapContextGetData: the address of the context's memory, the caller's or the one Core Graphics allocated; 0 when it has none). The notification constants `NSWindowDidChangeBackingPropertiesNotification` (posted when the window's backing scale factor or color space changes) and `NSWindowDidChangeScreenNotification` (posted when the window moves to another screen). Each 1:1. Shipped in tag v0.11.4 (`577da74`); `PHP_APPKIT_VERSION` stays 0.11.3. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-11-19

* **Version**: 0.11.2 in `PHP_APPKIT_VERSION` (`php_appkit.h`). 790 / 7210 (11.0%). Shipped in tag v0.11.2 (`8600a8b`).
* `IOSurface` (IOSurface.framework): initWithProperties:, lockWithOptions:seed: / unlockWithOptions:seed: (kern_return_t as `int`; the seed is an address, or 0), baseAddress, bytesPerRow, width, height, isInUse, setAttachment:forKey:, attachmentForKey:, `IOSurfacePropertyKey*` names, `kIOSurfaceColorSpace`, `kIOSurfaceLock*`. `CGBitmapContext::create` (its own class, a `CGContext`; `CGContext` is no longer final), `CGContext::setBlendMode` (`CGBlendMode`), `CGColorSpace::copyICCData`, `NSColor::CGColorSpace`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-11-15

* Quartz `CGEvent` create / getType / setType (`CGEventType|int`) / getDoubleValueField / setDoubleValueField; `NSEvent` magnification, rotation, pressure, stage and stageTransition. `NSOpenGLContext::initWithCGLContextObj`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-11-14

* `CFDataCreateMutable`, `CFDataSetLength`, `CFDataGetMutableBytePtr`, `CFDataGetBytes`, and the `CFRange` value class. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-11-12

* `WKWebView`, `WKWebViewConfiguration`, `WKNavigation` and `NSURLRequest` (WebKit.framework); main-thread sites `main-thread-wkwebview-*`. `CMTime`, `AVPlayerItem`, `AVPlayer`, `AVPlayerView`, their enums and `AVPlayerItemDidPlayToEndTimeNotification` moved to [ext-avkit](/docs/{{version}}/ecosystem/standalone-extensions/avkit/overview); AVKit, AVFoundation and CoreMedia are no longer linked. `NSURL` stays. The installer and `PHP_INSTALL_HEADERS` put `php_appkit.h`, `php_appkit_api.h`, `src/runtime.h` and `src/controls.h` under `$(php-config --include-dir)/ext/appkit` for extensions whose classes extend appkit's; `appkit_box_cf_as` boxes a CF object as a given `CFType` subclass. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-11-10

* `NSAnimationContext`; `NSCollectionView` / `NSCollectionViewFlowLayout` / `NSCollectionViewItem` / `NSIndexPath`; `NSSegmentedControl` (`NSSegmentSwitchTracking`, `NSSegmentStyle`, `NSSegmentDistribution`); `NSToolbar` / `NSToolbarItem` (`NSToolbarDisplayMode`, `NSWindowToolbarStyle`, `NSWindow` toolbar (+set)); `NSMutableArray` / `NSArray`; `NSTableView` row height, `makeViewWithIdentifier:owner:`, insert/remove rows with animation, `reloadDataForRowIndexes:columnIndexes:`, `noteNumberOfRowsChanged`, `rowForView:`; `CALayer` opacity, presentationLayer, cornerRadius; `NSView` setBoundsOrigin:, alphaValue, animator, identifier. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-28

* **Version**: 0.11.0 in `PHP_APPKIT_VERSION` (`php_appkit.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change. SurfaceTest expects `NSPopUpButton`'s parent `NSButton`, as the 2026-10-23 surface change declared. Built and loaded on Homebrew PHP 8.4 NTS and ZTS: 347 passed, 10 skipped on each.

### 2026-10-27

* `NSAlert` alertStyle (`NSAlertStyle`), showsSuppressionButton and suppressionButton (+set); `NSSavePanel` allowedContentTypes and showsHiddenFiles (+set), each with its own main-thread site; `UTType` typeWithFilenameExtension: and identifier (UniformTypeIdentifiers framework, any thread); `NSPasteboard` availableTypeFromArray: and changeCount. Array setters skip entries of the wrong type. 669 / 7210. Shipped in tag v0.11.0 (`PHP_APPKIT_VERSION` 0.11.0).

### 2026-10-26

* `NSResponder::interpretKeyEvents` (its own main-thread site); glue `ObjCFocusView` forwards `keyDown:`, `keyUp:`, `flagsChanged:`, `insertText:replacementRange:` and `doCommandBySelector:` to PHP handlers (false = NSView's own) and conforms to `NSTextInputClient`, holding a dead key's marked text itself. 658 / 7210. Shipped in tag v0.11.0 (`PHP_APPKIT_VERSION` 0.11.0). [glue](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/glue-trampolines)
* Glue `ObjCFocusView` forwards the standard edit actions `cut:`, `copy:`, `paste:`, `selectAll:`, `undo:`, `redo:` with their sender (false = next responder), answering `respondsToSelector:` for each only while a handler is set. Shipped in tag v0.11.0 (`PHP_APPKIT_VERSION` 0.11.0). [glue](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/glue-trampolines)

### 2026-10-24

* `NSScroller` `rectForPart:` (scroller coordinates) and `testPart:` (window coordinates, as an event's `locationInWindow`): a scroller that tracks its own knob drag, so the app's loop runs during it. Shipped in tag v0.11.0 (`PHP_APPKIT_VERSION` 0.11.0).

### 2026-10-23

* `NSComboBox` (object values as strings), `NSScroller` (style, knob proportion, hit part, width per style, the preferred-style notification), `NSTrackingArea`, `NSButton` image, image position (`NSCellImagePosition`) and bordered, `NSMenuItem` image, `NSControl` refusesFirstResponder, `NSView` convertRect:toView: and tracking areas, `NSEvent` phase / momentumPhase / trackingArea (`NSEventPhase`), `NSWindow` child windows (`NSWindowOrderingMode`) and convertRectToScreen:, `NSTabView` insertTabViewItem:atIndex:. `NSPopUpButton` extends `NSButton`, as the header declares. Each new UI method has its own main-thread site; NSEvent and NSTrackingArea readers have none. 655 / 7210. Shipped in tag v0.11.0 (`PHP_APPKIT_VERSION` 0.11.0). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)


### 2026-10-22

* Key-view loop: `NSView` nextKeyView (+set); `NSWindow` initialFirstResponder (+set), selectNextKeyView:, selectPreviousKeyView:, setAutorecalculatesKeyViewLoop:; `NSResponder` acceptsFirstResponder; glue `ObjCFocusView` (acceptsFirstResponder handler) and `ObjCKeyWindow` (keyDown: handler; false = NSWindow's own). Each with its own main-thread site. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface), [glue](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/glue-trampolines)
* Coverage: `scripts/support.php` writes `SUPPORT.md` (every live AppKit method and property accessor from clang's AST dump of the SDK headers, bound or not; protocol methods not counted; a stub method on a subclass counts for the ancestor's member) and the README API badge; `--check` compares without the date. 609 / 7210 on the macOS SDK.
* Fix: an enum read with an int fallback (`NSEvent::type()`, button and menu item `state`) crashed on a value no case has: Zend answers it with SUCCESS and no case. It now returns the int. An `NSOpenPanel` sheet posts the private event type 21. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-21

* `NSAlert`, `NSPanel`, `NSSavePanel`, `NSOpenPanel` (each UI method with its own main-thread site; both `beginSheetModalForWindowCompletionHandler` forward a `^(NSModalResponse)` block), `NSPasteboard` (any thread), `NSAlertFirstButtonReturn`, `NSModalResponseOK`, `NSModalResponseCancel`, `NSPasteboardTypeString`. Shipped in tag v0.10.5 (`PHP_APPKIT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-20

* `NSWindow` sheets (`beginSheetCompletionHandler` forwards a `^(NSModalResponse)` block to the closure, `endSheet`, `endSheetReturnCode`, `sheets`, `attachedSheet`, `sheetParent`), `NSButton::keyEquivalent` / `setKeyEquivalent`, `NSView::isHiddenOrHasHiddenAncestor`; each with its own main-thread site. Shipped in tag v0.10.5 (`PHP_APPKIT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* `NSMenu::performKeyEquivalent` (its own main-thread site), `CGEvent::createKeyboardEvent`, `getFlags`, `setFlags`, the arrow, F1-F12, Delete, Home, End, Page Up and Page Down function-key characters, `NSBackspaceCharacter`, `NSTabCharacter`. AppKit matches a key equivalent's Shift exactly only for a key event that carries its Quartz event (`eventWithCGEvent`); one made with `keyEventWithType…` matches Shift loosely. Shipped in tag v0.10.5 (`PHP_APPKIT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-18

* `NSOutlineView` (outline column, expand/collapse, item ↔ row, reload, indentation), `NSTableView` double action, clicked row, `scrollRowToVisible:`, `NSString` (`stringWithString:`, `UTF8String`; every AppKit string boxes as it), `NSNotification::userInfo`, `NSCarriageReturnCharacter` / `NSEnterCharacter`. Each new UI method carries its own main-thread site. Shipped in tag v0.10.5 (`PHP_APPKIT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-16

* 1:1 remediation, 0.10.2. Names and types native: `CMTime::make` / `makeWithSeconds` / `getSeconds`, `CFType::copyDescription`, `NSRequestUserAttentionType::*_REQUEST`, `NSTextBlockValueType::*_VALUE_TYPE`, `glyphRangeForCharacterRangeActualCharacterRange`, `?CFAllocator` on CF creators, `?CGEventSource` on CGEvent creators, `?NSGraphicsContext` on NSEvent constructors, every struct field required. New 1:1 bindings: `CGColor`, `CFAllocator`, `CGEventSource::create`, `NSError`, `NSLayoutDimension` / `NSLayoutXAxisAnchor` / `NSLayoutYAxisAnchor` (the `…ToConstant` methods on the dimension), CALayer backgroundColor / contents / contentsGravity / masksToBounds, `NSColor` CGColor / colorWithCGColor: / colorUsingColorSpace:, `NSWindow` canBecomeKeyWindow / canBecomeMainWindow, `NSGridCell::emptyContentView`, `ObjCObserver::OPTION_PRIOR`, `kCGError*`, `kIOReturnSuccess`. Pass-through: CGError / IOReturn returned as `int` (out-parameters by reference), null from CF/CG creates, AppKit's clamps and exceptions, availability through the unrecognized-selector exception; the main-thread gate only on AppKit UI classes. Kept refusals only at eight probed crash sites, each `/* binding:<id> */` with a `tests/Probes` test and the `--enable-appkit-probes` build. Glue forwards only: `ObjCOpenGLView` hands `(view, dirty)` with no make-current/flush, `ObjCStageWindow` `on`/`off` handlers for both overrides, `ObjCObserver` native options + context + whole change dictionary, local monitor return passed to AppKit, delegate structs and `char` marshalled both ways, `createDirect` untagged. Invented API removed: NSView `layer*` helpers and `setLayer:` wantsLayer toggling, `NSAttributedString::attributeAtIndex`, NSColor sRGB conversion, NSGridView null ↔ empty cell, `ObjCStageWindow::canBecomeKey` / `setCanBecomeKey`, `CMTime::withSeconds` / `seconds`, `CFType::description`. AGENTS.md. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface), [glue](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/glue-trampolines), [errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/errors-and-threads)
* NSSplitView (divider style, positions, arranged subviews, holding priorities), NSTabView and NSTabViewItem, NSEvent local event monitors (compare-app split and tabs, C2). 0.10.2. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-14

* Text storage attributes (NSMutableAttributedString, NSTextStorage, foreground and background colour names), NSTextBlock and paragraph text blocks, NSClipView scrolling and bounds notifications, NSTextView selection, resizing and max size, NSTextContainer size and width tracking, NSLayoutManager glyph ranges and rects, the monospaced system font; NSRange returned (compare-app text panes, C1). Shipped in tag v0.10.1 (`PHP_APPKIT_VERSION` 0.10.1). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* attribute:atIndex:effectiveRange:; colour, paragraph-style, font and link attribute values of the wrong class refused with TypeError instead of failing at draw time (C1 final review). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-10

* `NSParagraphStyle` alignment, `NSMutableParagraphStyle` init / setAlignment:, `NSParagraphStyleAttributeName`: attributed text draws by its paragraph style, not the field's alignment, so a centred link needs one. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* NSAttributedString, NSLinkAttributeName and NSFontAttributeName, NSTextField attributed text, selectable and editing-attributes, NSURL URLWithString / absoluteString, NSWorkspace openURL (toolkit links). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* `NSWindow` makeFirstResponder: / firstResponder, `NSMenu` update: for the Edit menu (HumanInput slice 29). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-09

* `NSEvent::pressedMouseButtons` and `CGEventSource::keyState` (`CGEventSourceKeyState`, `CGEventSourceStateID`): the button and key state AppKit's own tracking loops (controls, menus) keep the release events of. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* Input for HumanInput's appkit engine and the macOS pad source (slice 19): key `NSEvent`s and the key, wheel and delta accessors, `eventWithCGEvent:` over a new `CGEvent` binding (scroll wheels, other buttons, motion deltas), `mouseLocation`, moved-event tracking and the window at a point on `NSWindow`, `NSApplicationDidResignActiveNotification`, and GameController.framework (`GCController` with wireless discovery, background events and player index; extended and micro gamepads; elements). `PHPAppKitBlockCallout` is declared in `runtime.h` for every block-taking selector. Measured on macOS 15.4.1: GameController input reaches the active app only; 15.4.x reads `shouldMonitorBackgroundEvents` back false; discovery's completion handler is never called; a `CGEvent` scroll or mouse event has window number 0 and a screen location. Linking GameController costs no measurable launch time. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* `NSMenu` popUpMenuPositioningItem:atLocation:inView: and cancelTracking. For context menus (HumanInput slice 27). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* `NSView` hitTest:, convertPoint:fromView:, isFlipped; `NSEvent` mouseEventWithType:…pressure:, buttonNumber. For right-click mail (HumanInput slice 26). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-08

* Staged-window scaffold: everything a game engine's window layer asks of a bare AppKit window, no input (HumanInput comes after). Window modes (min/max/aspect, origin, frame↔content rect, zoom, minimize, native full screen + collection behavior, borderless + level, see-through/shadowless/click-through, occlusion), `NSScreen`, `CGDisplay`/`CGDisplayMode` (modes incl. HiDPI, set, capture/release, shielding level), partial redraw (`ObjCDrawView` + `setNeedsDisplayInRect:` + `NSGraphicsContext`/`CGContext`, `CGDataProvider::createDirect` reading a framebuffer in place, `CGImage::createWithImageInRect`), vsync (`CADisplayLink` + `CAFrameRateRange` + `NSRunLoop`, `NSOpenGLContext` swap interval), `NSProcessInfo` activities + `IOPMAssertion`, Dock icon. Links IOKit. Suite 199 on Homebrew PHP 8.4 NTS and ZTS. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface), [glue](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/glue-trampolines)
* For the staged-window stager: `NSWindow` alphaValue (+set), `NSView` safeAreaRect, `NSApplication` requestUserAttention: / cancelUserAttentionRequest: with `NSRequestUserAttentionType`, `NSImage::initWithCGImageSize`. `ObjCStageWindow` (key status as a flag; borderless windows take focus); `NSWindow` init allocates the called class. Suite 204.
* `CGImage::create` measures a `createDirect` provider by its recorded size, not a copy; its short-provider error reads "must provide N bytes for that description, it holds M".

### 2026-10-06

* OpenGL views: `NSOpenGLPixelFormat`, `NSOpenGLContext`, `NSOpenGLView`, the `ObjCOpenGLView` trampoline (`drawRect:` calls PHP with the view's context current, then flushes), the `NSOpenGLPFA*` constants, and `NSView::setNeedsDisplay()` / `needsDisplay()`. Built with `GL_SILENCE_DEPRECATION`, linked against `OpenGL.framework`. Suite 159 on Homebrew PHP 8.4 NTS and ZTS. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-05

* `CALayer::sublayers()` / `addSublayer()`: a layer a toolkit nests (Qt's container layer holds its `CAMetalLayer`) is reached from the view's layer. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)
* Extension version is 0.10.2. Layers: `CALayer` (`layer`, `contentsScale`), `NSView::layer()` / `setLayer()`, `NSObject::fromPointer()` checked against the called class. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-04

* Extension version is 0.10.1. `CFData::create()` also copies `$length` bytes at a trusted address.

### 2026-10-03

* Pixels from bytes: `CFData`, `CGDataProvider`, `CGColorSpace`, `CGImage` and their constants; `NSView::setLayerContents()` takes a `CGImage` as well as an `NSImage`; `NSWindow::backingScaleFactor()`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface)

### 2026-10-02

* Toolkit primitives slice: view/layout/colour/font, stack and grid, controls, table, KVO + notification observers, AVKit video. [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface) rows, new [layout](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/layout-bindings) and [video, now ext-avkit](/docs/{{version}}/ecosystem/standalone-extensions/avkit/overview); delegate `@` returns now box PHP strings and numbers.
* Review fixes: delegate object returns retained (+1 autoreleased); callouts refuse foreign threads; `ObjCObserver` rolls back a refused key path; notification blocks take the 1:1 queue (`NSOperationQueue`); constructors/factories build the called class; `CMTime` carries flags/epoch; `NSRange`/`CMTime` readers checked; KVO geometry as value classes; getters for every new setter; `NSCell` + table cell/view readers. [callouts](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/callouts), [video, now ext-avkit](/docs/{{version}}/ecosystem/standalone-extensions/avkit/overview), [layout](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/layout-bindings), [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface).
* NSView content hugging / compression resistance, NSScrollView contentView, anchor inequalities, NSView visibleRect / scrollPoint:, NSFontManager, layer contents/gravity/masking + kCAGravity*, NSControlTextDidChangeNotification / NSTextDidChangeNotification, NSView menu, NSControl sendAction:to:, NSTimeZone + NSDatePicker timeZone, AVPlayer actionAtItemEnd, NSTextView/NSTableView background colour, NSTextView layout manager / text container measuring (AppKit driver containers need them). [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface).

### 2026-10-01

* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface): NSWindow, NSView, NSMenu, NSMenuItem, NSRect, NSSize, the window/menu enums, NSApplication menu and About calls; ownership note. New [glue trampolines](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/glue-trampolines).

### 2026-09-30

* Bundle created with ext-appkit 0.10.0: [surface](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/binding-surface), [run-loop modes](/docs/{{version}}/ecosystem/standalone-extensions/appkit/guide/run-loop-modes), [object model](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/object-model), [callouts](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/callouts), [errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/appkit/architecture/errors-and-threads), [build](/docs/{{version}}/ecosystem/standalone-extensions/appkit/runbooks/build-install-test), [adding a binding](/docs/{{version}}/ecosystem/standalone-extensions/appkit/runbooks/adding-a-binding).
