# Sodium chunk building and weak 4 GB Chromebooks

This is a follow-up to [`PERFORMANCE_AUDIT.md`](PERFORMANCE_AUDIT.md). It answers two questions:

1. *Can Sodium be integrated into the chunk building so it's less laggy?*
2. *What actually helps on a weak 4 GB Chromebook?*

Every claim cites the same evidence conventions as the audit: `HTML:L<n>` is a line of `Unstable Client.html`,
`classes.wasm #<idx>` is a function in the decoded client module, and "JSBody" is a JavaScript `@JSBody` method extracted
from that module. Nothing in `Unstable Client.html` was modified.

---

## 1. Short answers

**Can Sodium be added to this file?** Not by editing the HTML. The file only contains *compiled output*: a 152 MB WebAssembly-GC
module with 276,073 functions, produced by TeaVM from the Java client. Sodium is Java code that hooks into Minecraft through
Mixins at build time. To add it, someone has to put Sodium's renderer into the Java build and recompile with the same TeaVM
toolchain. That toolchain (the "gaius" builder, `pack122.mjs`, and the Java sources) is not in this repository. Patching
Sodium into the compiled module by hand is not realistic.

**Would Sodium help if whoever owns the build added it?** Somewhat, but less than you would hope, and not for the biggest
reason Sodium is fast on PC:
- About half of Sodium's design is **already here** in a custom form (section 2).
- Sodium's biggest PC win is **multi-threaded** chunk building. In this build every Java thread is a green thread on the one
  browser thread (`classes.wasm #6959 java.lang.Thread::start` → `EventQueue::offerWasmGC` → `Fiber::start`;
  `teavm.memoryRequirements` says `"shared": false`). Sodium's builder threads would become fibers that still run on the
  main thread, between frames.
- Sodium's mesher and compact vertex format *would* help: less CPU per section and less memory, which matters on 4 GB
  machines. See section 3.

**What helps a 4 GB Chromebook the most, today, without rebuilding?** A launch URL with tuning parameters the client
already reads (section 4), plus in-game settings (section 5). For whoever maintains the build, section 6 lists the rebuild
changes ranked for 4 GB devices, and section 7 describes the "Sodium-style" change that would fix chunk-building lag at its
root: building meshes in a Web Worker.

---

## 2. What this build already has: a Sodium-style region renderer

The build ships Sodium's **settings screens only**: `net.caffeinemc.mods.sodium.client.gui.*` and `client.config.*`, with
zero `RenderSectionManager`/`ChunkBuilder`/`OcclusionCuller` functions (audit R-2). Terrain uses vanilla
`SectionCompiler` (`#64060`) and `SectionRenderDispatcher` (`#10305 runTask`), but the *drawing* is replaced by a
browser-specific system, `dev.gaius.browser.BrowserChunkRegions` (53 functions), which copies Sodium's core ideas:

| Sodium idea | Equivalent already in this build |
|---|---|
| Render **regions** grouping many sections into shared buffers | `BrowserChunkRegions::region` (#23742), `$Region::allocate` (#23743), `$Region::removeArena` |
| **Arena** allocator inside region buffers, with defragmentation | `$Arena::firstFit` (#11974), `$Arena::allocate`, `$Arena::free` (#11262), `$Arena::compact` (#21252), `$Arena::mergeRanges` (#139731) |
| One multi-draw per region and layer | `BrowserChunkRegions::prepareChunkRenders` (#139549, 11 KB), `rangesJs`/`multiDrawRangesJs` → `__gaiusGL.drawElementRanges` → `WEBGL_multi_draw.multiDrawElementsWEBGL` |
| Region-relative vertex positions | `BrowserChunkRegions::offsetPositions` (#23741) |
| Base vertex without `glMultiDrawElementsBaseVertex` | `BrowserChunkRegions::rebasedIndices` (#21251): indices are rewritten to absolute values at upload, so terrain draws need no base vertex (WebGL has none) |
| Shared quad index buffer | `BrowserChunkRegions::quadMesh` (#23740), `$Arena::createIndices` (#23787), `uploadLayerIndexBuffer` (#137689) |
| Reusing the draw plan across frames | `BrowserChunkRegions::savePlan` (#139730), `samePlanSections` (#139728) |

The region renderer can be turned off with `?chunkRegions=0` (JSBody: `q!=='0'&&q!=='false'`). **Leave it on.** It is the
faster path.

So "add Sodium" really means adding the two remaining pieces: **Sodium's mesher and vertex format**, and something that gets
meshing **off the main thread**.

---

## 3. If the build owner integrates Sodium's chunk builder: what it takes

### 3.1 What Sodium's builder would bring here

| Benefit | Applies in the browser? | Notes |
|---|---|---|
| Multi-threaded meshing | **No** | no shared memory and no WASM threads on `file://`. TeaVM's WasmGC backend has no thread support, so builder threads become main-thread fibers |
| Faster per-section meshing (Sodium's `BlockRenderer`/`FluidRenderer`, cheaper AO and light sampling, less per-quad overhead) | **Yes** | inferred 1.3–2× less CPU per section than vanilla `SectionCompiler::compile`. Not measured here |
| Compact vertex format | **Yes** | upstream Sodium uses 20 bytes per vertex versus vanilla's 32-byte `BLOCK` format (upstream versions, not verified in this binary). That is about 37% less mesh memory, upload bandwidth and GPU memory. On Chromebooks the GPU shares the 4 GB, so this is also RAM |
| Graph-based occlusion culling | **Small** | vanilla 1.21 already has a BFS `SectionOcclusionGraph` |
| Fewer draw calls through regions | **Already done** | `BrowserChunkRegions` (section 2) |

### 3.2 Porting obstacles (for whoever has the source)

1. **Threads.** Configure Sodium's `ChunkBuilder` with **0 worker threads** and run its tasks inline from
   `dev.gaius.browser.BrowserRenderScheduler`, which already enforces a per-frame budget (`effectiveFrameWorkBudgetNanos`
   #16848, `shouldContinueDrain` #67957). Otherwise every builder "thread" is a fiber that parks and resumes through the event
   queue, allocating `Fiber$PendingCall` objects (audit G-2).
2. **Base vertex.** Sodium draws each section with `glMultiDrawElementsBaseVertex`. WebGL2 has no base vertex, and the draft
   `WEBGL_draw_instanced_base_vertex_base_instance` extension is generally not exposed. Reuse
   `BrowserChunkRegions::rebasedIndices` to bake absolute indices at upload, and draw through `drawElementRanges`. Do **not** let
   Sodium's draws fall into `__gaiusGL.cacheShiftedIndexBuffer` (audit R-3), which rewrites indices on the CPU per draw.
3. **Buffer mapping and staging.** Sodium prefers persistent mapped buffers (`glBufferStorage`). WebGL has none, and here
   `glMapBufferRange` is emulated with CPU staging (`BrowserOpenGL::mapBufferRange` #136667, `acquireMappedStaging`).
   Force Sodium's **fallback** upload path (plain `glBufferSubData`).
4. **Arena copies.** Sodium's arena compaction uses `glCopyBufferSubData`. Copies between element and vertex buffers force
   CPU shadows and `getBufferSubData` readbacks (`crossKindBufferCopy`, audit R-4). Keep index data in separate buffers so every
   copy stays within one kind.
5. **Vertex attribute alignment.** WebGL requires attribute offsets and strides that are multiples of the component size.
   Sodium's compact format is 4-byte aligned, which is fine. Check that no attribute triggers
   `markBufferShadowRequired(…,'misaligned-attrib-binding')`.
6. **Shaders.** Sodium's GLSL `330 core` shaders must pass through `BrowserOpenGL::translateShaderSource` (#211628) to
   GLSL ES 3.00. Expect to fix integer and float literal suffixes and `uint` usage.
7. **Mixin conflicts.** The browser layer already patches `LevelRenderer`/`SectionRenderDispatcher` (render scheduler,
   regions). Sodium replaces those paths, so either retarget the browser scheduler at Sodium's `RenderSectionManager` or keep
   the browser region renderer and port only Sodium's mesher and vertex format into vanilla's `SectionCompiler` path. **The
   second option is far less work and keeps the region renderer that already works.**
8. **Size.** Sodium's renderer adds about 1–2 MB of WASM (estimate). That is acceptable if the 50.7 MB `name` section is
   stripped at the same time (audit M-3).

**Effort estimate:** porting only the mesher and vertex format into the existing pipeline takes days to a couple of weeks.
A full Sodium renderer port takes several weeks. Either way, the main-thread meshing problem remains. That needs section 7.

---

## 4. Chromebook launch URL: no rebuild, no HTML edit

Open the file with these query parameters. In ChromeOS's address bar, append them after `.html`:

```
file:///…/Unstable%20Client.html?dpr=0.5&meshMaxMs=4&meshMinMs=1&gaiusRenderFast=0&gpuPacing=0&spPrewarm=0&totalShadowMB=128&singleShadowMB=32
```

| Parameter | What it does (evidence) | Why it helps a 4 GB Chromebook |
|---|---|---|
| `dpr=0.5` | The pixel-ratio resolver returns `clamp(forced,0.2,3.0)` when `dpr` is set (JSBody defining `__gaiusResolvePixelRatio`). The auto-DPR logic also stops (`HTML:L1820`: `if (urlParams.has("dpr") …) return;`) | renders 1/4 of the pixels. Chromebook GPUs are fill-rate-bound, so this is usually the **largest FPS gain**. Try `0.6` or `0.75` if text is too blurry |
| `meshMaxMs=4&meshMinMs=1` | The adaptive meshing budget reads these (JSBody `BrowserRenderScheduler::adaptiveFrameWorkBudgetMillis`: defaults `3` and `12` ms) | stops chunk building from taking up to 12 ms of each frame. Chunks load a little slower but frames stay smooth (audit C-2) |
| `gaiusRenderFast=0` | JSBody `BrowserRenderScheduler::detectFastProfile` returns `cores>=4` unless this is set. Many weak ARM Chromebooks report 4–8 cores and wrongly get the "fast" profile (`#67957 shouldContinueDrain`: 32 tasks per frame instead of 8; fixed fallback budget 6 ms instead of 3 ms) | fewer chunk tasks per frame |
| `gpuPacing=0` | JSBody `BrowserGlfw::scheduleFrameYield`: `gaiusPacingOff=…get('gpuPacing')==='0'` disables the fence pacer | no `gl.flush()` per frame, no timer polling that adds 4 ms steps (audit R-6) |
| `spPrewarm=0` | `HTML:L10285–10330`: by default, on the world-select screen, a second worker receives the 16.9 MB server gzip and **imports the whole 91 MB integrated-server script in advance** (`preload-imported`); it is kept for up to 90 s | saves a large chunk of RAM on the world screen, where 4 GB devices are already near their limit. The cost is a slower world start |
| `totalShadowMB=128&singleShadowMB=32` | `HTML:L1564–1572`: default caps are **1024 MB / 256 MB** of CPU shadow copies of GPU buffers | bounds a potential gigabyte of copies. **Check rendering**: if terrain or GUI glitches, raise to `256`/`64`. Do not use `0`, which falls back to 1024 |

Parameters to **avoid** on Chromebooks: `diag=…`, `glErrors=1`, `glStats`, `preserveDrawingBuffer=1`,
`gaiusServerTickTelemetry=1`, `gaiusMobAiTelemetry=1`. They add per-call GPU syncs or telemetry (audit R-10). `chunkRegions=0`
turns off the faster region renderer.

You can bookmark the URL. For multiplayer-only use, `spPrewarm=0` costs nothing.

---

## 5. In-game settings for 4 GB Chromebooks

The cost of chunk building and chunk memory grows with the **square** of render distance. Columns loaded = (2·RD+1)²:

| Render distance | Chunk columns | Relative work |
|---:|---:|---:|
| 12 | 625 | 1× |
| 8 | 289 | 0.46× |
| 6 | 169 | 0.27× |
| 4 | 81 | 0.13× |

Recommended settings:
- **Render distance 5–6, simulation distance 5.** Each column is up to 24 sections tall in 1.21, so dropping from 12 to 6
  cuts meshing and section memory by about 3.7×. Simulation distance mainly reduces the integrated server's work (audit G-1).
- **Graphics: Fast. Clouds: Off. Particles: Minimal. Entity shadows: Off.**
- **Smooth lighting: Off** and **Biome blend: Off (1×1)**. Both cut work inside the chunk mesher, which runs on
  the main thread.
- **Mipmap levels 0–1.** Fewer texture uploads and less GPU memory.
- **No shader packs.** The shader-pack layer wraps 33 WebGL methods and adds full-screen passes (audit R-9). It is far too
  heavy for Chromebook GPUs.
- **Avoid Litematica schematics.** They run a second chunk-meshing pipeline (`ChunkRenderDispatcherLitematica`).
- **Voice chat only when needed.** Mic capture uses a main-thread `ScriptProcessorNode` and the Opus codec runs on the main
  thread (audit L-7).
- Close other tabs and apps before booting. Boot is the riskiest moment for memory (section 6).

---

## 6. Rebuild fixes ranked for 4 GB devices

These need edits to the HTML or a rebuild. They are listed for whoever maintains the build, not applied here.

| Rank | Fix | Saves | Audit ref |
|---:|---|---|---|
| 1 | Decode payloads into one exact-size buffer, one payload at a time; defer the server payload until singleplayer starts | ≈135 MB (measured: scratch 246.7 → 111.2 MB), plus 100–200 MB of boot peak from concurrency | M-1, M-2 |
| 2 | Revoke the 152 MB WASM Blob URL after the module loads | ≈152 MB resident | M-5 |
| 3 | Strip the 50.7 MB WASM `name` section | ≈50 MB resident, −7.8 MB download (measured) | M-3 |
| 4 | **A low-memory profile**: the client never reads `navigator.deviceMemory` (0 uses). When it is ≤ 4: `dpr` 0.6, mesh budget 1–4 ms, no "fast" profile, `spPrewarm` off, shadow caps 128/32 MB, render distance capped at 6 | applies the section 4 URL automatically | new |
| 5 | Keep the 86.4 MB asset pack compressed per file (or in OPFS) instead of fully inflated in RAM; load only the selected language (−5.1 MB) | up to ≈80 MB resident | M-6 |
| 6 | Decode sounds with the browser's `decodeAudioData`, keep them only on the JS side, cap the cache (LRU) | bounds a cache that can grow without limit (all sounds ≈1.07 GB) | L-6 |
| 7 | Turn off packet compression for the local server (`network-compression-threshold=-1`) | CPU on both threads per chunk | C-4 |
| 8 | Compile the integrated server to WasmGC (native 64-bit `long`, no BigInt) | server TPS and chunk generation speed | G-1 |

A sketch of rank 4. It is placed at the top of the launcher script (`HTML:L1430`) and runs before anything reads the URL or
these globals:
```js
(() => {
  const lowMem = (navigator.deviceMemory || 8) <= 4;
  if (!lowMem) return;
  const u = new URL(location.href), p = u.searchParams, set = (k, v) => { if (!p.has(k)) p.set(k, v); };
  set("dpr", "0.6"); set("meshMaxMs", "4"); set("meshMinMs", "1"); set("gaiusRenderFast", "0");
  set("spPrewarm", "0"); set("totalShadowMB", "128"); set("singleShadowMB", "32");
  if (u.search !== location.search) history.replaceState(history.state, "", u);   // later reads see the params
})();
```
(It relies on every reader using `location.search` at read time. Readers that cache `urlParams` must run after this line.
That holds if it is placed first in the first script.)

---

## 7. The "Sodium-style" fix that would actually remove chunk-building lag: a mesh worker

On PC, Sodium is smooth mainly because meshing happens **off the render thread**. The browser equivalent is a Web Worker.
`SharedArrayBuffer` is not available on `file://`, so the worker must use message passing with transferable buffers:

```
main thread (client)                                 mesh worker (small separate WASM-GC module:
                                                     SectionCompiler or Sodium's mesher + block models)
section marked dirty
  └─ snapshot: block-state ids (16³ palette indices),
     light arrays, neighbour borders  ──postMessage(transfer)──►  build mesh
                                                                  └─ vertex + index ArrayBuffers
  ◄──────────────────────────────── postMessage(transfer) ───────┘
BrowserChunkRegions arena upload (bufferSubData)     (no copies: buffers are transferred both ways)
```

- **Snapshot size:** about 8 KB of palette indices + about 4 KB of light per section, plus thin neighbour borders. That is
  cheap to copy on the main thread (estimate).
- **The worker needs the block-model and atlas data once**, sent at startup or rebuilt from the asset pack inside the worker.
- **Two workers** suit 4-core Chromebooks. More would compete with the integrated-server worker.
- **What stays on the main thread:** only the upload and the draw. Meshing spikes (audit C-2) disappear, whatever the
  render distance.
- **Effort:** several weeks for whoever owns the Java build. It is the change most likely to make chunk loading smooth on
  weak hardware, more than porting Sodium's renderer.

---

## 8. Corrections to `PERFORMANCE_AUDIT.md` made alongside this document

- **R-4:** the default CPU buffer-shadow cap is **1024 MB total / 256 MB per buffer**, set by the launcher at
  `HTML:L1564–1572`. The earlier "64 MB" was the JSBody's fallback, which the launcher overrides. The summary table and fix
  plan were updated to match, and the fix plan gains item 1b (lower the cap).
