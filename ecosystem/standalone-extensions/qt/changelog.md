# Changelog

What changed in this package, newest first.

### 2026-11-28

* **Version**: 0.11.3 in `PHP_QT_VERSION` (`php_qt.h`). 826 / 11435 (7.2%). Shipped in tag v0.11.3 (`da76584`).
* `scripts/gen-enum.php` takes `--until=<major>.<minor>:<Name>` (`#if QT_VERSION < QT_VERSION_CHECK(…)`). `QStyle_StandardPixmap.inc` is regenerated from Qt 6.11.2 with `--until=6.12:NStandardPixmap`, so the build no longer fails on Homebrew Qt 6.12.0 (NStandardPixmap 79 → 83). The four tab-scroll pixmaps stay unbound until 0.11.4. [enums](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/generating-enums)
* `QGraphicsScene`, `QGraphicsView`, `QGraphicsObject`, and `QGraphicsVideoItem` (a video output drawn in a `QGraphicsView` with no native window). New sites `qapp-graphics-scene` and `qapp-graphics-view`. `QStyle::standardIcon` and `QStyle\StandardPixmap`. `install-debian-trixie.sh` now preflights `Qt6WebEngineCore` / `Qt6WebEngineWidgets` (`qt6-webengine-dev`). `QApplication::setStyle` and `setPalette`, `QPalette::setColor` with `QPalette\ColorGroup`, `currentColorGroup` (+set). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface), [build](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/build-install-test)

### 2026-11-27

* `QWebEngineView` page (+set), `QWebEnginePage` (isLoading, url, title, runJavaScript, settings, scripts), `QWebEngineSettings`, `QWebEngineScript` / `QWebEngineScriptCollection`, `QWebEngineLoadingInfo` (the `loadingChanged` signal hands a value object), and glue `QWebEngineConsolePage` (site `qguiapp-web-engine-console-page`). `QMediaPlayer::loops()`. `QComboBox` sizeAdjustPolicy (`QComboBox\SizeAdjustPolicy`) and setItemIcon. `QAction::setIcon`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-11-26

* `QFontMetricsF::elidedText` (`Qt\TextElideMode`). `QStyleHints` colorScheme / setColorScheme / unsetColorScheme (`Qt\ColorScheme`, under Qt version guards). `QScrollArea` verticalScrollBar / horizontalScrollBar. `QMessageBox` textFormat (+set). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-11-25

* `QBoxLayout::insertLayout`, `QGridLayout::addLayout`, `QLayout::removeItem` (a PHP `QLayout` is accepted where Qt takes a `QLayoutItem *`). `QEasingCurve` (value, `QEasingCurve\Type`) and `QVariantAnimation` easingCurve (+set). `QPainter` can be constructed on a `QPaintDevice`, with end / isActive / setClip*. `QWidget` lower, stackUnder, maximum size, autoFillBackground, next/previousInFocusChain. `QScrollArea::viewport`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface), [layout](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/layout-and-geometry)

### 2026-11-24

* `QWidget` cursor (+set), unsetCursor, toolTip (+set). `QCursor` (value: ctor(`Qt\CursorShape`), shape). `QLineEdit` setFrame / hasFrame, maxLength, clear button, addAction (`QLineEdit\ActionPosition`). `QPushButton` autoDefault. `QLabel` indent (+set). `QIcon::fromTheme` also takes `QIcon\ThemeIcon`. The `QCursor` constructor before a `QGuiApplication` still has no refusal site (Qt aborts). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-11-23

* **Version**: 0.11.2 in `PHP_QT_VERSION` (`php_qt.h`) and the version test (set 2026-11-10). It carries what is logged since 0.11.1: Qt WebEngine (`QWebEngineView`), the item views, `QPainter` and `QPaintDelegate`, `QPixmap::copy`, the `QEventFilter` release fix, `QWidget::focusWidget`, `insertAction` and `removeAction`. The README API badge is still 671 / 11435 (5.9%), unchanged from v0.11.1 (`SUPPORT.md` is still dated 2026-11-07). Linux CI cells run in `usftechacg/php-qt:<8.4|8.5>-<nts|zts>` (built from `.github/ci/Dockerfile`, Qt WebEngine included) so they install nothing; macOS setup is unchanged. Shipped in tag v0.11.2 (`e966133`). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* CI: the Linux cells used to install Qt from apt on the runner. That depended on the runner's cloud: an AWS-hosted runner's Ubuntu mirror served the 133 MB at ~20 kB/s, an Azure one in 2 s. Qt WebEngine has been in `config.m4` since 2026-11-10; Homebrew's `qt` carries it.

### 2026-11-22

* `QWidget::insertAction(?QAction $before, QAction $action)` and `QWidget::removeAction(QAction $action)`, no refusal beyond the deleted-wrapper check every object argument has (a `ValueError` naming the argument). A null or foreign `$before` appends, as Qt documents; the widget does not own the action and `removeAction` does not delete it. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-11-21

* `QWidget::focusWidget(): ?QWidget`, no refusal. On a window it is the widget that gets focus when the window is activated, also while another window is active (`hasFocus()` is false then). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-11-12

* Fix: `QEventFilter` released the watched object's wrapper after the callback depth had dropped, so a callable that gave up PHP's last other reference to an owned, parentless watched object had it deleted while Qt was still sending it the event (SIGSEGV in `QCoreApplicationPrivate::sendThroughObjectEventFilters`, seen closing a `QMainWindow` from its own close-event filter). The depth now covers the release. [signals](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/signals)

### 2026-11-10

* `QWebEngineView` (Qt WebEngine linked): constructor (site `qapp-web-engine-view`), `load`, `setHtml` (with a base URL), `title`, `url`, `stop`, `back`, `forward`, `reload`. Signals `loadStarted()`, `loadFinished(bool)`, `titleChanged(QString)`, `urlChanged(QUrl)`. `config.m4` requires `Qt6WebEngineCore` and `Qt6WebEngineWidgets` >= 6.4. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface), [build](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/build-install-test)
* `QPixmap::copy(?QRect)` (null copies the whole pixmap), no refusal.
* `QAbstractButton` autoExclusive / setAutoExclusive. `QAbstractItemView` verticalScrollBar / horizontalScrollBar (QAbstractScrollArea's, bound here as QAbstractScrollArea is not).
* `QModelIndex` (row, column, isValid, data), also handed to PHP by signals such as `clicked(QModelIndex)`. `QAbstractItemModel` rowCount, columnCount, index, data, setData; `QStandardItemModel` (ctor, setRowCount, setColumnCount, insertRows, removeRows, clear). `QAbstractItemView` model, setModel, itemDelegate, setItemDelegate, iconSize, setIconSize, indexAt. `QMainWindow::addToolBar(QToolBar *)`.
* `QListView` (view mode, flow, wrapping, resize mode, movement, grid size, spacing, uniform item sizes; enums `QListView\ViewMode`, `Flow`, `ResizeMode`, `Movement`) and `QToolBar` (addWidget, addSeparator, movable, floatable, icon size, tool button style). Both constructors go through `phpqt_construct_widget`'s qapp-widget check (sites `qapp-list-view`, `qapp-tool-bar`).
* `QPainter` (save, restore, setRenderHint, setOpacity, setPen(QColor), setBrush, setFont, fillRect, drawRect, drawRoundedRect with `Qt\SizeMode`, drawPixmap(QRect, QPixmap), drawText(QRect, int, QString, QRect *br)) and `QStyleOptionViewItem` (rect, state: the `QStyleOption` data members). Both are lent for one delegate call only, then read as gone.
* Glue `QPaintDelegate`: a `QStyledItemDelegate` subclass whose paint, sizeHint and editorEvent call the PHP callables; a null callable leaves the call to `QStyledItemDelegate`. `QAbstractItemDelegate` (private ctor), `QStyledItemDelegate` (ctor).
* Probes `qapp-font-metrics` and `qapp-font-info`: Qt 6.11 builds `QFontMetricsF` and `QFontInfo` before an application and qFatals (SIGABRT) on the first read, not in the constructor. The probes now read `ascent()` and `fixedPitch()`; both sites stay.

### 2026-11-09

* `QAbstractAnimation` (start with `QAbstractAnimation\DeletionPolicy`, stop, duration), `QVariantAnimation` (start/end value as QVariant, duration), `QPropertyAnimation` (ctor), `QGraphicsEffect` / `QGraphicsOpacityEffect` (ctor, opacity), and `QWidget::setGraphicsEffect` / `graphicsEffect`. No refusal beyond the argument conversion the QVariant marshalling already does. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-28

* **Version**: 0.11.0 in `PHP_QT_VERSION` (`php_qt.h`); `branch-alias` `dev-main` is `0.11.x-dev`. Promoted with the Venusian 0.11 ecosystem. No API or behaviour change. SurfaceTest drops `QScrollBar` from the private-constructor rows: it has had a public constructor since 2026-10-23. Built and loaded on Homebrew PHP 8.4 NTS and ZTS (208 passed, 26 skipped each) and the Pi on 8.4 ZTS (206 passed, 28 skipped).

### 2026-10-27

* `QMessageBox` icon (`QMessageBox\Icon`, generated from qmessagebox.h) and checkBox (+set); `QFileDialog` nameFilters (+set) and filter (+set, `QDir\Filter` generated from qdir.h, or an int of or-ed bits); `QClipboard` clear and mimeData; `QMimeData` (constructor, hasText, formats). `scripts/gen-enum.php` reads an enumerator marked `QT_DEPRECATED_VERSION_X_*("…")`, as Qt 6.11 marks `QDir::Modified`. 647 / 11435. Shipped in tag v0.11.0 (`PHP_QT_VERSION` 0.11.0).

### 2026-10-26

* `QKeyEvent::matches()` with `QKeySequence\StandardKey` (generated from qkeysequence.h); `QInputMethodEvent` (constructor with the preedit text and an attribute list, `setCommitString`, `commitString`, `preeditString`), `QInputMethodEvent\AttributeType` and the struct `QInputMethodEvent\Attribute`; the event filter boxes an input method event as its class. 634 / 11435. Shipped in tag v0.11.0 (`PHP_QT_VERSION` 0.11.0).

### 2026-10-24

* `QWidget::style()`, `QStyle` (abstract, the application's style object) with `subElementRect()`, `QStyle\SubElement` (generated from qstyle.h, identical on Qt 6.4 and 6.11), and the value classes `QStyleOption` (`initFrom()`) and `QStyleOptionButton`, held as its `QStyleOption` base: a face laid out inside the rect the style draws a push button's contents into. Shipped in tag v0.11.0 (`PHP_QT_VERSION` 0.11.0).

### 2026-10-23

* Fix: a process that freed its `QApplication` before a widget or window segfaulted in `~QWidget` (xcb). PHP's shutdown does that when a reused object handle puts a window after the application. With no application, an owned parentless widget or window is left to the process exit. Shipped in tag v0.11.0 (`PHP_QT_VERSION` 0.11.0). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* `QCompleter`, `QAbstractItemModel` (abstract), `QStringListModel`, `QIcon`, `QToolButton`, `QActionGroup`; `QComboBox` editable, line edit, completer, insert policy, edit text; `QAbstractButton` icons, `QPushButton` flat; a public `QScrollBar` constructor; `QWheelEvent::phase`; `QWidget::mapToGlobal`, accessible name; `QTabWidget::insertTab`. Enums `Qt\ToolButtonStyle`, `Qt\CaseSensitivity`, `QComboBox\InsertPolicy`, `QCompleter\CompletionMode`, `QToolButton\ToolButtonPopupMode`. New sites `qapp-scrollbar`, `qapp-tool-button` (QToolButton through `phpqt_construct_widget`'s `qapp-widget` check). Shipped in tag v0.11.0 (`PHP_QT_VERSION` 0.11.0). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* `QWidget::clearFocus`. No new site. Shipped in tag v0.10.5 (`PHP_QT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-22

* `QWidget` `focusPolicy` / `setFocusPolicy` (`Qt\FocusPolicy`, generated with its checks) and static `setTabOrder`; `QKeyEvent` `text`, `isAutoRepeat`, `nativeScanCode`, `nativeVirtualKey`. No new site. Shipped in tag v0.10.5 (`PHP_QT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* Coverage: `scripts/support.php` writes `SUPPORT.md` (every public member function name of QtCore, QtGui and QtWidgets classes, from clang++'s AST dump of each public class header; signals found through `QT_ANNOTATE_ACCESS_SPECIFIER`; a stub method on a subclass counts for the base that declares it, through every public base) and the README API badge; `--check` compares without the date. 570 / 11435 on Qt 6.11.2.
* `QMessageBox` `addButton`, `setDefaultButton`, `setEscapeButton`, `clickedButton`; `QFileDialog` (its constructor at site `qapp-file-dialog`), `setFileMode`, `setAcceptMode`, `setOption`, `setDirectory`, `selectFile`, `selectedFiles`; `QGuiApplication::clipboard` (`?QClipboard`: Qt warns and returns nullptr before an application, and lives, so no refusal), `QClipboard` `setText`, `text`; the generated `QMessageBox\ButtonRole`, `QFileDialog\FileMode`, `AcceptMode`, `Option`, `QClipboard\Mode`; shipped in tag v0.10.5 (`PHP_QT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). An unshown native `QFileDialog` keeps no selection; Qt's own dialog (`DONT_USE_NATIVE_DIALOG`) does. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-20

* `QWidget` `window`, `windowFlags`, `setWindowFlags`, `windowModality`, `setWindowModality`; the generated `Qt\WindowModality`; `QPushButton` `isDefault`, `setDefault`; shipped in tag v0.10.5 (`PHP_QT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). `setParent` keeps its one-argument form: PHP holds it to `QObject::setParent(?QObject)`, so the flags of a child window go through `setWindowFlags`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-19

* `QWheelEvent` (constructor, `pixelDelta`, `angleDelta`, `position`, `globalPosition`, `source`; filters box wheels as it), the generated `Qt\ScrollPhase` and `Qt\MouseEventSource`, and `QStyleHints::mouseDoubleClickInterval` / `mouseDoubleClickDistance`, shipped in tag v0.10.5 (`PHP_QT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface), [signals](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/signals)

### 2026-10-18

* `QTreeWidget` and `QTreeWidgetItem`. Shipped in tag v0.10.5 (`PHP_QT_VERSION` 0.10.5; there are no v0.10.3 or v0.10.4 tags). Item lifetime as for table items: `PhpTreeWidgetItem`, owned by the tree or parent once Qt stored it. `QTreeWidgetItem*` signal arguments arrive as the item's wrapper. `data()` reads a QVariant through the signal-argument conversion. `QBrush`, `QColor`, `QFont` and `QPixmap` now cross both ways as QVariants and as signal arguments. Also `QAbstractItemView\ScrollHint`, `QTreeWidgetItem\ChildIndicatorPolicy`, `QKeyEvent` (filters box key presses and releases as it), and the generated `Qt\ItemDataRole` and `Qt\Key`. The constructor carries the `qapp-tree-widget` site. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface), [object model](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/object-model), [signals](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/signals)
* Event constructors refuse ints wider than their C type instead of truncating them: `QKeyEvent` key (int) and modifiers, `QMouseEvent` button, buttons and modifiers, `QContextMenuEvent` modifiers (32-bit masks). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* `scripts/gen-enum.php` handles three more cases: deprecation messages that hold commas, digit names (`KEY_0`), and names that differ only in case (`DEAD_a` / `DEAD_A`). Its output for the enums already generated is unchanged. [generating enums](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/generating-enums)

* Qt 1:1 (0.10.2): every method is one native call under Qt's name, parameters and defaults. Value classes `QPoint`, `QPointF`, `QSize`, `QRect`, `QDate`, `QKeySequence`, `QByteArray` replace arrays and strings; `QThread`, `QLayoutItem`, `QPointingDevice`, `QCalendarWidget`; window flags on the widget constructors; applications take `(int &$argc, array $argv, int $flags)`; `invokeMethod` takes the connection type; `QTextEdit\ExtraSelection` is the struct; `QImage` borrows its buffer with Qt's cleanup function; `QMenu::popup(QPoint)`, `addMenu(title)`, `QUrl::toString(options)`; abstract classes are abstract. `QSurfaceFormat::setDefaultFormat` and `QCoreApplication::setAttribute`/`testAttribute` with `Qt\ApplicationAttribute`: a GL widget composites only when its context shares with the window's, which on macOS means the same profile as Qt's default. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface), [layout](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/layout-and-geometry), [object model](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/object-model)
* Qt answers for itself: refusals stay only where a probe showed a crash, each with its `bindings.json` site and a test in `tests/Probes` (`--enable-qt-probes`); the main-thread and second-application checks are macOS-only. [errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/errors-and-threads), [build](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/build-install-test)
* Signal arguments of the value types reach PHP in their classes; `QEventFilter` hands over every event as `(watched, event)`. [signals](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/signals)
* `Qt::NoTitleBarBackgroundHint`'s check is guarded for Qt 6.9, so the extension builds on Qt 6.4–6.8 again.

### 2026-10-16

* `QSplitter`, `QSplitterHandle` and `QTabWidget` (compare-app split and tabs, C2). Shipped in tag v0.10.2 (`PHP_QT_VERSION` 0.10.2; there is no v0.10.1 tag). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* The Debian/Ubuntu installer checks for Qt 6.4, the floor config.m4 builds against (Ubuntu 24.04 ships 6.4.2). Shipped in tag v0.10.2 (`PHP_QT_VERSION` 0.10.2; there is no v0.10.1 tag).

### 2026-10-14

* QColor, QBrush, QTextCharFormat, QTextCursor, QTextBlock, QTextEditExtraSelection values; QTextDocument; QScrollBar; QFontDatabase::systemFont; QPlainTextEdit cursor, extra selections, wrap mode, interaction flags and scroll bars (compare-app text panes, C1). Shipped in tag v0.10.2 (`PHP_QT_VERSION` 0.10.2; there is no v0.10.1 tag). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* QTextCursor::movePosition and the QTextCursor\MoveOperation enum (C1 final review: a wrapped line's last row). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* QPlainTextEdit::viewport, whose resizes re-wrap the text (C1 final review). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* QEvent constructor for the types Qt sends as a plain QEvent, so a test can deliver window activation without the OS granting it (C1 final review). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-10

* `QInputEvent::setTimestamp` (ms, not negative), so tests stamp events the way Qt stamps real ones. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* QLabel openExternalLinks and textInteractionFlags (`Qt\TextInteractionFlag`, generated), its linkActivated / linkHovered signals documented, QDesktopServices::openUrl (toolkit links). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* `QApplication::focusWidget`, `QWidget::setFocus`/`hasFocus`, and the edit slots (cut, copy, paste, selectAll, undo, redo) of `QLineEdit` and `QPlainTextEdit`, plus `QLineEdit::selectedText`, for the Edit menu (HumanInput slice 29). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-09

* `QMenu::popup(x, y)`: a menu at a global point, returning at once. For context menus (HumanInput slice 27). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* Compiled into PHP (`--enable-qt` in php-src, as `venusian build` does), the Qt libraries join PHP's link line (macOS frameworks and their `-F` included); before, only a shared build linked them and the static link failed on every Qt symbol. Compiled in without ext/sockets, `Socket` arguments are not accepted instead of failing to compile. [build](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/build-install-test)
* `extra.venusian.system` in composer.json: the apt packages `venusian build` installs to compile the extension, the run-time packages a `.deb` carrying it depends on or recommends beyond what `dpkg-shlibdeps` sees, and the Homebrew packages for a dev install.
* Floor Qt 6.4 (Ubuntu 24.04): five `QEvent` checks guarded by `gen-enum.php --since`; build.json apps on the 24.04 image compile ext-qt. [generating enums](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/generating-enums)
* `QEventFilter` callbacks get the event as a third argument, alive only during the call; `QEvent`, `QInputEvent`, `QMouseEvent`, `QContextMenuEvent` (+ enums `QContextMenuEvent\Reason`, `QInputDevice\DeviceType`); `QCoreApplication::sendEvent`, `QApplication::widgetAt`, `QWidget::mapFromGlobal`, `QGuiApplication::styleHints()`/`QStyleHints`. For right-click mail (HumanInput slice 26). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-06

* `QWindow::destroy()`; `QVulkanInstance` is made on the main thread only. Suite 108 on Homebrew PHP 8.4 NTS and ZTS, 107 + 1 skipped on the Pi. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* `QVulkanInstance` over an application's `VkInstance` and `QVulkanInstance::surfaceForWindow()`; `QWindow::setVulkanInstance()`/`vulkanInstance()`, `resize()`, `close()`. Freeing the instance destroys and detaches the windows using it; `create()` without a QGuiApplication is a QtException (Qt dereferenced a null platform). macOS needs `QT_VULKAN_LIB` naming the loader. Suite 107 on Homebrew PHP 8.4 NTS and ZTS, 106 + 1 skipped on the Pi (Qt on Wayland). [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)
* `QOpenGLWidget` and the `QOpenGLPainter` trampoline (`paintGL()` runs PHP with the context current and the widget's framebuffer object bound); the build needs Qt6OpenGL and Qt6OpenGLWidgets. `QSurfaceFormat` and `QOpenGLWidget::setFormat()`/`format()`: macOS gives a widget a legacy 2.1 context unless it asks for 4.1 core; the Pi's default is desktop GL 3.1 (GLSL 1.40). A slot Qt destroys frees its callable with its ancestors marked as tearing down: an owned, parentless ancestor freed then goes to `deleteLater()` instead of being deleted under Qt (it segfaulted or deadlocked). Suite 101 on Homebrew PHP 8.4 NTS and ZTS, 100 + 1 skipped on the Pi. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface), [object model](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/object-model)

### 2026-10-05

* Extension version is 0.10.2. `QWindow` (surface type, `winId`, create/show/hide, size, pixel ratio), `QSurface\SurfaceType`, `QWidget::createWindowContainer()`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-04

* Extension version is 0.10.1. `QImage` copies from an address as well as a string: the constructor's `$data` widens to `string|int`, an address trusted to hold `$bytesPerLine × $height` readable bytes (an ext-fb buffer's `pointer()`), never 0. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-03

* Pixels from bytes: `QImage` (a deep copy of the bytes it is given), `QImage\Format`, `QPixmap::fromImage()`. [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)

### 2026-10-02

* Toolkit primitives slice, ext side. [Surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface): QLayout/QBoxLayout/QVBoxLayout/QHBoxLayout/QGridLayout, QWidget geometry/size-policy/style/font/enabled methods, QObject::children; QLabel, QAbstractButton/QPushButton/QCheckBox, QAbstractSlider/QSlider, QComboBox, QLineEdit, QPlainTextEdit, QDateEdit, QProgressBar, QFrame, QScrollArea, QAbstractItemView/QTableWidget/QTableWidgetItem, QFont, QPixmap; QUrl, QAudioOutput, QMediaPlayer, QVideoWidget. Enums `Qt\AlignmentFlag` (generated), `QSizePolicy\Policy`, `Qt\Orientation`, `Qt\AspectRatioMode`, `Qt\ScrollBarPolicy`, `QLineEdit\EchoMode`, `QFont\Weight`, `QFrame\Shape/Shadow`, `QAbstractItemView\SelectionBehavior/SelectionMode`, `QMediaPlayer\PlaybackState/MediaStatus/Error`.
* New: [layout](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/layout-and-geometry), [video](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/video). [Object model](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/object-model): value objects and the table item's second owner. [Signals](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/signals): QDate as ISO string. [Build](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/build-install-test): Qt Multimedia required by `config.m4` and both installers.
* `phpqt_qstring`/`phpqt_return_qstring` and the widget constructor templates moved into `runtime.h`.
* Driver review bindings: `QGridLayout` row/column stretch and `addItem(QSpacerItem)`, `QSpacerItem`, `QBoxLayout::stretch`, `QLayout::invalidate`, `QLabel::textFormat` + `Qt\TextFormat`, slider single/page step, `QPixmap::scaled` transformation + device pixel ratio, `QWidget::devicePixelRatioF`, `QDateEdit::calendarWidget`/`minimumDate`, `invokeMethod` arguments. Value objects gained a `forget` hook so every owner-held kind (table item, spacer) clears its back-pointer the same way.
* `QAbstractItemView::clearSelection`, `QTableWidget::selectedItems`, `QTableWidgetItem::row` ([surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)): a driver reads which row is selected, including none, and clears it.
* `QMetaObject::invokeMethod(object, member)` ([surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface)): emits a signal by name, so drivers' tests can drive `returnPressed()` without a keyboard.
* Review fixes: [layout](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/layout-and-geometry) holds for widgets added before installation; `insertWidget` and `setItem` range checks; Qt-made table items tracked through an item prototype, `horizontalHeaderItem`; `QPixmap` refused before a QGuiApplication; a second `__construct()` refused; `QSlider` defaults to vertical as Qt; `QFont` weight takes the 1–1000 scale; `QMediaPlayer::isAvailable`; installers require a Multimedia backend plugin ([object model](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/object-model), [video](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/video), [build](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/build-install-test)).

### 2026-10-01

* Runbooks [adding a binding](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/adding-a-binding), [generating enums](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/generating-enums).
* [Surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface): QWidget, QMainWindow, QMenuBar, QMenu, QAction, QDialog, QMessageBox, QEventFilter, installEventFilter/removeEventFilter, QAction\MenuRole, generated QEvent\Type and Qt\WidgetAttribute with the generator. [Signals](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/signals): QEventFilter.

### 2026-09-30

* Bundle created with ext-qt 0.10.0: [surface](/docs/{{version}}/ecosystem/standalone-extensions/qt/guide/binding-surface), [object model](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/object-model), [signals](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/signals), [errors and threads](/docs/{{version}}/ecosystem/standalone-extensions/qt/architecture/errors-and-threads), [build](/docs/{{version}}/ecosystem/standalone-extensions/qt/runbooks/build-install-test).
