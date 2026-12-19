# Async transfers and the libusb pump

Submit, collect, cancel, completion; pumping libusb by timeout or by joining its poll descriptors to an event loop.

## Transfers

| Function | Does |
|---|---|
| `ftdi_write_data_submit(ctx, $data, $size): ?FTDITransferControl` | copies `$size` bytes of a string into an owned buffer; an int `$data` is an address, sent without a copy |
| `ftdi_read_data_submit(ctx, $size, $buf = 0): ?FTDITransferControl` | owned `$size`-byte buffer, or the memory at address `$buf` |
| `ftdi_transfer_completed($tc): int` | `tc->completed`; 1 once collected/cancelled |
| `ftdi_transfer_data_done($tc): int` | waits, frees `tc`, returns bytes moved or libftdi code; -1 if already collected/cancelled |
| `ftdi_transfer_read_done($tc): string\|false` | same, returns the bytes read; false on failure or already collected |
| `ftdi_transfer_data_cancel($tc): void` | cancel with zero timeout, frees `tc` and buffer; repeat = no-op |

Null from a submit: no device open (error string "USB device unavailable", see [libftdi guards](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/guide/libftdi-15-guards)) or libftdi's own submit failure. Buffer lives in the object until collected, cancelled, or object/context teardown cancels it. See [objects](/docs/{{version}}/ecosystem/standalone-extensions/ftdi/api/objects).[^ftdi-c]

Memory given by address is the caller's: never freed here, and valid until the transfer is collected or cancelled, by a call or by teardown. `ftdi_transfer_data_done()` collects such a read without copying; `ftdi_transfer_read_done()` copies the bytes out of it as for an owned buffer.

Read semantics are libftdi's: a read submit first serves bytes already in libftdi's read buffer, so it can be complete on return.

## Pumping libusb

Transfers progress only while libusb handles events on `ctx->usb_ctx`.

- Blocking: `ftdi_handle_events_timeout(ctx, $us)` → `libusb_handle_events_timeout_completed`, returns libusb code. Loop until `ftdi_transfer_completed()`.
- Event loop: `ftdi_get_pollfds(ctx)` → `list<['fd', 'events']>` (libusb `POLLIN`/`POLLOUT` bits). Watch those fds; when any fires, `ftdi_handle_events_timeout(ctx, 0)`. Bound the wait by `ftdi_get_next_timeout(ctx)` → `['result', 'usec']` (`result` 1 = deadline in `usec`, 0 = none). `ftdi_pollfds_handle_timeouts(ctx)` = `libusb_pollfds_handle_timeouts()`: nonzero when libusb's own descriptors cover its timeouts, 0 when the caller must also honour `ftdi_get_next_timeout()`.

All pump functions need an initialised context (`Error` otherwise).[^ftdi-c]

[^ftdi-c]: ftdi.c
