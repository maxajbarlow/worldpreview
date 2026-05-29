# WorldPreview → 26.1.2: BLOCKED (render-pipeline rewrite)

Status after porting the rest of the chain (SpeedrunAPI, Atum, state-output, fastreset,
Hermes all done): **WorldPreview cannot be ported in the current effort** — and this blocks
SeedQueue, which depends on WorldPreview's preview-rendering for its wall.

## The blocker (evidence-based)

No 26.1.x WorldPreview exists anywhere (upstream tops out at 1.19.3; the tildejustin fork at
1.17.1). WorldPreview's purpose is rendering a *generating* world on the loading screen, done
via ~23 mixins deep into the client render pipeline. That pipeline was **replaced wholesale**
between 1.19 and 26.1.2:

- **`LevelRenderer.renderLevel`** (the core injection target of `WorldRendererMixin`) now is:
  `renderLevel(GraphicsResourceAllocator, DeltaTracker, boolean, CameraRenderState, Matrix4fc,
  GpuBufferSlice, Vector4f, boolean, ChunkSectionsToRender)` — a GPU-buffer / `RenderPass`
  architecture with extracted render state. The old immediate-mode `renderLevel(MatrixStack, …)`
  it injects into no longer exists.
- The chunk-build classes it hooks are **gone**: `net.minecraft.client.render.chunk.ChunkBuilder`,
  `BuiltChunk`, and `RenderPhase` have no 26.1.2 equivalent at any path — chunk rendering is now
  a Sodium-style `ChunkSectionsToRender` + GPU buffer-slice system.
- `BlockModelRenderer`/`BlockRenderManager`, `ClientChunkManager`/`ClientChunkMap`,
  `ThreadedAnvilChunkStorage` — all renamed/restructured.

So WorldPreview's render mixins target methods/classes that are **deleted or fundamentally
restructured**. This is not a mapping translation; it's re-architecting the preview renderer
onto 26.1.2's extracted-render-state + GPU-buffer pipeline — a multi-week rendering-engine port,
and one that cannot be verified without a real display (it is purely visual).

## What IS done

The non-render WorldPreview concern — **state output** — is already delivered as a standalone
26.1.2 mod (`maxajbarlow/state-output` branch `port/26.1.2`), which WorldPreview historically
just delegates to.

## Recommendation

WorldPreview (and therefore SeedQueue) needs a dedicated rendering-port effort against 26.1.2's
new pipeline, ideally once Sodium 0.8.x's 26.1.2 internals are a reference. It is out of reach of
a mechanical mixin port and out of reach of headless verification.
