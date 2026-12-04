# Signals

String-signature connect through a moc-free dynamic slot; argument marshalling; slot lifetime.

## Overview

`PhpSlot` = a `QObject` subclass holding a PHP callable. `QObject::connect()` normalises the signature (`QMetaObject::normalizedSignature`), finds the signal with `indexOfSignal`, and calls `QMetaObject::connect(sender, index, slot, QObject::staticMetaObject.methodCount(), Qt::DirectConnection)`. Activation arrives in `PhpSlot::qt_metacall`; after `QObject::qt_metacall` subtracts QObject's own methods the id is 0, which invokes the callable. No moc, no generated metaobject. A signal the class lacks gets what Qt's own string connect gives: Qt's warning and the invalid connection.[^qobject]

Arguments, typed by the signal's `QMetaMethod::parameterMetaType`: bool, integer and float types as PHP scalars; `QString`/`QByteArray` as strings; `QDate`, `QPoint`, `QPointF`, `QSize`, `QRect`, `QUrl`, `QKeySequence`, `QBrush`, `QColor`, `QFont`, `QPixmap`, `QModelIndex` and `QWebEngineLoadingInfo` as copies in their PHP classes (`QDateEdit::dateChanged` hands a `QDate` over; `QListView::clicked` hands a `QModelIndex`); `QSocketDescriptor` as the int fd; enums as ints (`QMediaPlayer::MediaStatus` arrives as the `QMediaPlayer\MediaStatus` case value); `QObject*` boxed; `QTreeWidgetItem*` as the wrapper PHP holds for the item (a new tree-owned one if none), null as null. The same conversion (`phpqt_variant_to_zval`) reads a `QVariant`: `QTreeWidgetItem::data()` returns what it holds, null when it holds nothing or a type with no PHP class. A `QObject*` that is the emitting sender maps to the sender's own wrapper even during `destroyed()`, when Qt has already cleared its QPointers.[^runtime]

Lifetime:

* Slots live in a per-request list. The sender's `destroyed` `deleteLater`s its slot.
* `QObject::disconnect(Connection)` severs the connection, frees the callable, and deletes the slot (`deleteLater` when called from inside a callback).
* `QMetaObject\Connection` going out of scope does not disconnect, as in Qt.
* `QTimer::singleShot(msec, callable)`: the slot is the functor's context; it fires, frees the callable, `deleteLater`s itself.
* `QImage`'s cleanup function: a slot with one bound argument (`cleanupInfo`), fired once on its own thread (queued there from another), then freed.
* RSHUTDOWN deletes every remaining slot (disconnecting it) and frees its callable while the engine can still free it.

`QEventFilter` is a `PhpSlot` subclass overriding `eventFilter(watched, event)`: it shares the slot's call path and request-end teardown, hands PHP every event as `(watched, event)` and returns PHP's bool to Qt. The callable reads `$event->type()` itself. `phpqt_box_event` boxes the most specific bound class by `dynamic_cast`, in order: `QContextMenuEvent`, `QMouseEvent`, `QKeyEvent`, `QWheelEvent` (a `QSinglePointEvent`, not a `QMouseEvent`, so it needs its own branch), `QInputEvent`, else `QEvent`. `eventFilter()` counts as inside a Qt callback until it has released its two argument wrappers, not only while the callable runs: Qt goes on sending the event to the watched object after the filter returns, so when the callable dropped PHP's last other reference to an owned, parentless watched object, releasing the argument `deleteLater()`s it and does not delete it under Qt (`tests/EventsTest.php`).

`QMetaObject::invokeMethod()` converts PHP arguments the other way, to the parameter types of the member of that name and arity (`phpqt_zval_to_variant`), the value classes included, and makes the native call with the connection type given.

A callable that throws leaves the exception pending; later callbacks in the same Qt call are skipped and the exception surfaces when `processEvents`/`exec` returns to PHP.

[^runtime]: PhpSlot, argument conversion
[^qobject]: QObject::connect / disconnect
