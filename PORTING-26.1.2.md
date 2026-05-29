# WorldPreview → Minecraft 26.1.2 porting assessment

**Honest status: large port, not started beyond analysis. Not runtime-tested
(requires launching MC).**

Upstream target: MC **1.16.1**, Yarn. Upstream maintains per-version branches only up
to **1.19.3** — there is no existing 26.1.x branch to start from, so this is a fresh
forward-port across ~7 major versions of rendering refactors.

Size: ~2,053 Java LOC across 34 files, **29 mixins**.

## Why it's hard

WorldPreview renders the world *while it is still generating* on the loading screen, and
exposes "state output" (run-state for tools like livesplit). That means it hooks the most
version-volatile parts of the client:

- World/level loading lifecycle (`LevelLoadingScreen`, server world-gen progress) — the
  spawn-prep flow was rewritten (in 26.1.2 it's `PrepareSpawnTask` + `LevelLoadListener`,
  nothing like 1.16's `WorldGenerationProgressTracker`).
- The render pipeline: 1.16 immediate-mode `WorldRenderer` + `MatrixStack` →
  26.1.2 uses extracted render state (`GameRenderState`, `LevelRenderState`), a new
  `Camera`/projection path, and `GuiGraphicsExtractor` for HUD. The preview-render mixins
  must be re-authored against this.
- Yarn → Mojang mapping translation throughout.

## Port path

1. 26.1.2 Loom build (Mojmap + Java 25) — template from speedrun-timer mod.
2. Start from the **state-output** feature (least render-coupled) to get a compiling base.
3. Re-author the preview renderer against the extracted-render-state pipeline; this is the
   bulk of the work and the part most likely to need several in-game iterations.

## Effort + verification

Estimated multi-week port. **Cannot be validated without launching the game** — the entire
point is visual (does the world draw on the loading screen, does the camera read correctly),
which is impossible to confirm headlessly.
