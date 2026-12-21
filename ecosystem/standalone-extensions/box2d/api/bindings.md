# Bindings

Every function, class and constant ext-box2d binds, by Box2D header, and the only translations from C.

## Counts

Box2D main `1b7aa84014e40caeb90cd80523d08f1473a2ebbc` (3.3.0): base.h 9, id.h 21, math_functions.h 98, collision.h 73, types.h 21, box2d.h 399 = 621 functions. 213 constants (macros + enums, including HexColor). 90 stub classes (87 structs + opaque `b2DynamicTree`, `b2Recording`, `b2Replay`) + `b2AssertionError`. One stub per header.[^stubs]

Release-branch counts at v3.1.1 were 505 / 72 / 27.

## Translations (only these)

- Struct → `final class`, typed property per field, field order, ctor = C aggregate init (zero defaults, fresh nested). Ids are structs.
- Fixed C array → list (output holds `count` entries; `colorCounts` is 24, `indexA`/`indexB` full). Struct pointer lists → list props, count props kept.
- `const T*` in → object. Scalar out → by-ref. In/out struct → updated in place. Input array+count → `array, int`. Output array+capacity → `?array &$list, int $capacity`, returns count.
- `uint8_t* data, int count` → `string, int`. Packed 64-bit IDs and ticks return int on 64-bit PHP and unsigned decimal strings on 32-bit PHP. Both accept decimal strings on input. Mask fields sign-extend PHP ints.
- Narrow ints range-checked → `ValueError`.
- Callback + `void* context` → `callable` + `mixed $context` unchanged. Callback fields → `?Closure`.
- Static consts → same-name functions returning fresh instances.
- Opaque handles: `b2DynamicTree`, `b2Recording`, `b2Replay`; private constructors; destroyed on free unless the matching Destroy ran; use after destroy → `ValueError`.
- WorldDef PHP drops `enqueueTask`/`finishTask`/`userTaskContext`; the binding still installs them when `workerCount > 1`.
- `b2SetAllocator`, `b2SetAssertCallback`, `b2InternalAssert`, `b2SetLogCallback` are not bound.

Callback signatures: the stubs.[^stubs]

[^stubs]: base, id, math_functions, collision, types, box2d stubs
