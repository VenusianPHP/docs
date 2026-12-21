# Bindings

Metal and CAMetalLayer classes bound as of 0.12.0, grouped the way the slice plan lists them.

## Overview

Every class below is `final`. Handles have a private constructor, `pointer()`, and `fromPointer()`. Enum cases are the SDK's macOS values.[^stubs]

## Device

`MTLCreateSystemDefaultDevice(): ?MTLDevice`. `MTLDevice`: `name`, `newCommandQueue`, `newTextureWithDescriptor`, `newBufferWithLengthOptions`, `newBufferWithBytesLengthOptions`, `newSamplerStateWithDescriptor`, `supportsTextureSampleCount`, `newLibraryWithSourceOptionsError`, `newRenderPipelineStateWithDescriptorError`, `newDepthStencilStateWithDescriptor`.

## Values and enums

`MTLOrigin`, `MTLSize`, `MTLRegion`, `MTLClearColor`, `MTLViewport`, `MTLScissorRect`. A `CGSize` is `[width, height]`. A `CGColorSpaceRef` is its int address, `0` for none. An `NSError` is `['domain', 'code', 'localizedDescription']`. No other extension's class appears in the API.

Enums: `MTLPixelFormat`, `MTLLoadAction`, `MTLStoreAction`, `MTLPrimitiveType`, `MTLIndexType`, `MTLTextureUsage`, `MTLStorageMode`, `MTLResourceOptions`, `MTLTextureType`, `MTLVertexFormat`, `MTLVertexStepFunction`, `MTLBlendFactor`, `MTLBlendOperation`, `MTLColorWriteMask`, `MTLSamplerMinMagFilter`, `MTLSamplerAddressMode`, `MTLCompareFunction`, `MTLStencilOperation`, `MTLCullMode`, `MTLWinding`, `MTLCommandBufferStatus`.

`MTLResourceOptions` packs three fields. PHP enum values cannot repeat, so `0` is `STORAGE_MODE_SHARED`. `CPU_CACHE_MODE_DEFAULT_CACHE` and `HAZARD_TRACKING_MODE_DEFAULT` are that same zero and are not separate cases.

## Resources

`MTLTextureDescriptor`, `MTLTexture`, `MTLBuffer`, `MTLSamplerDescriptor`, `MTLSamplerState`.

`MTLBuffer::contents()` is the address `contents` returns, or `0` when that pointer is nil. On an M1, a private buffer's pointer is not nil.

`replaceRegion…` takes a string or an address; a string must hold `bytesPerRow × height` bytes. `getBytes…` takes an address only and returns nothing.

## Pipelines

`MTLCompileOptions`, `MTLLibrary`, `MTLFunction`, `MTLVertexDescriptor` and its attribute and layout arrays and descriptors, `MTLRenderPipelineDescriptor`, `MTLRenderPipelineColorAttachmentDescriptor` and its array, `MTLRenderPipelineState`, `MTLStencilDescriptor`, `MTLDepthStencilDescriptor`, `MTLDepthStencilState`.

## Commands

`MTLCommandQueue`, `MTLCommandBuffer`, `MTLRenderPassDescriptor` and its colour, depth, and stencil attachments, `MTLRenderCommandEncoder`, `MTLBlitCommandEncoder`.

The render encoder binds textures and samplers to both stages by index: `setVertexTextureAtIndex`, `setVertexSamplerStateAtIndex`, `setFragmentTextureAtIndex`, `setFragmentSamplerStateAtIndex`. It draws instances with `drawPrimitivesVertexStartVertexCountInstanceCount` and `drawIndexedPrimitivesIndexCountIndexTypeIndexBufferIndexBufferOffsetInstanceCount`. The blit encoder copies between buffers with `copyFromBufferSourceOffsetToBufferDestinationOffsetSize`.

`commandBuffer`, `renderCommandEncoderWithDescriptor`, and `blitCommandEncoder` return autoreleased objects and are retained by `metal_box`, so they outlive the pool.

## Layer

`CAMetalLayer`, `CAMetalDrawable`. `MTLCommandBuffer::presentDrawable`. `nextDrawable()` may return null when the layer is not on screen. The suite checks shared layer state through AppKit without a window.

Staged-window presentation: `CAMetalLayer` `allowsNextDrawableTimeout` (false: `nextDrawable` answers null at once), `presentsWithTransaction`, `wantsExtendedDynamicRangeContent`, `colorspace` / `setColorspace` (a `CGColorSpaceRef` address, `0` for none, checked by CF type ID; the getter does not retain, so its address is good while the layer keeps that colour space), `EDRMetadata` (+set); `CAEDRMetadata::HDR10MetadataWithMinLuminanceMaxLuminanceOpticalOutputScale()`, `HLGMetadata()`; `CAMetalDrawable` `presentedTime`, `drawableID`; `MTLCommandBuffer` `presentDrawableAfterMinimumDuration`, `presentDrawableAtTime`. A submitted drawable can still report `presentedTime` of zero on CI. The tests do not require a presentation timestamp.

[^stubs]: PHP stubs
