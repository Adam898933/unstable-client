# Unstable Client: Performance & Stability Audit

> **Scope.** This is a read-only audit of `Unstable Client.html` (130,119,141 bytes, 10,363 lines,
> sha256 `149f5f84f3eff9f597635f8c10541e115261490d18bf7279d457015e3855e02b`). The audit changed nothing in the HTML.
> In this repository the file is a Git-LFS pointer. The real object was fetched into git's LFS cache
> (`git lfs fetch`, which leaves the working tree alone) and analysed from a copy in a scratch directory.
>
> **Citation conventions used throughout**
> - `HTML:L<n>` is a line of the original `Unstable Client.html`. Byte offsets are 0-based into the 130 MB file.
> - `classes.wasm #<idx> <Java::method> @<off>` is a function in the decoded client module (152,186,164 B). `<idx>` is the
>   WASM function index and `@<off>` is the body's byte offset inside the decoded `.wasm`.
> - `server.js:<line>` is a line of the decoded integrated-server script (91,051,776 B, 188,647 lines).
> - `vanilla:<path>` is an entry in the decoded `GAIUSVP1` asset pack (86,439,214 B).
>
> Each finding is labelled with a confidence. **Confirmed** means the code or bytes were read directly.
> **Inferred** means it follows from the code, but the runtime effect was not measured in a browser.
> No browser profiling run is included. The repo has no runnable harness, and the payload cannot be exercised headless
> without a GPU and the game's servers. Where the essay gives ms or MB figures, they come from byte counts, an
> offline replay of the page's own decoders in Node, or first-principles estimates, and the text says which.

> **Weak 4 GB Chromebooks / Sodium:** see [`CHROMEBOOK_AND_SODIUM.md`](CHROMEBOOK_AND_SODIUM.md). It has a launch URL
> that needs no edits to the HTML, and an assessment of whether Sodium's chunk building can be integrated.

---

## 0. Method

1. **Structure mapping without loading the file.** A Python scanner (`tools/map_structure.py`) indexed every line start,
   every `<script>/<style>/<link>/<canvas>/<audio>` tag (open/close byte offsets, attributes, body size), every `data:` URI,
   and every base64 run of 4 KB or more. It classified each block as **code** or **payload** by character-class ratio.
2. **Skeleton extraction.** Every payload body and data-URI base64 run was replaced by a one-line placeholder with the
   newline count preserved. The result is a 609 KB `skeleton.html` whose line numbers match the original exactly, so
   every `HTML:L<n>` citation can be checked against the real file.
3. **Offline payload decoding.** The page's own `compressedBlob122()` (HTML:L1146–1178) was ported line-for-line to Node
   (`tools/decode122.mjs`) and run on the five payloads, followed by gunzip.
4. **WASM-GC indexing and disassembly.** No GC-capable disassembler was available, so a self-contained one was written
   (`tools/wasmdis.py`, covering MVP + GC `0xFB` + bulk `0xFC` + exception-handling opcodes). It resolves function, type, field,
   global and local names from the 50.7 MB `name` section, and decodes interned string literals. It decoded all
   **276,073** function bodies with **zero** errors and produced a per-function table (instruction count, `struct.new` /
   `array.new` sites, call / `call_ref` / `call_indirect` counts, imports called) and a 458,096-edge direct call graph.
5. **@JSBody extraction.** TeaVM stores the JavaScript of every `@JSBody` method as a string literal in the module.
   At startup those strings are turned into functions with `teavmJso.createFunctionN`. All **474** bodies were extracted with
   their Java owner names (`org.lwjgl.opengl.BrowserOpenGL::*`, `org.lwjgl.glfw.BrowserGlfw::*`,
   `org.lwjgl.openal.BrowserOpenAL::*`, `dev.gaius.browser.*`). These bodies are the real GL, input, audio and frame-pacing
   implementation, so they are quoted as `JSBody <Owner::method>`.
6. **Five audit areas**: (1) WebGL rendering, (2) allocations and GC, (3) chunk meshing, culling, lighting and workers,
   (4) the main loop, ticks, input and audio, (5) startup and memory. Five parallel read-only sub-audits were started. They were
   stopped partway through and wrote no reports, so every finding below was checked directly against the code above.
   Some of their intermediate extractions, such as the @JSBody dump, were reused.

---

## 1. Anatomy of the file

### 1.1 Byte map

| Lines | Body bytes `[start, end)` | Size | Content |
|---|---|---:|---|
| L5–188 | `[105, 9643)` | 9.5 KB | `<script data-gaius-storage-guard="v1">`: storage guard, reload logic, keep-alive `setInterval(keep, 5000)` (L158) |
| L193–681 | `[9823, 21401)` | 11.6 KB | main `<style>` |
| L682–986 | `[21444, 45287)` | 23.8 KB | `<style data-gaius-boot-art="v2">`, including a 12.8 KB PNG data-URI (`--gaius-mojang-logo`, L683 @21483) |
| L989 | @45313 | — | `<canvas id="mc-canvas" tabindex="0">` |
| **L1011–1054** | `[46600, 45386710)` | **45.3 MB** | payload **classes**: base122 → gzip (39,672,558 B) → **152,186,164 B WASM-GC module** |
| L1055 | `[45386833, 45396327)` | 9.5 KB | payload **wasmrt** → 35,994 B TeaVM WasmGC runtime JS |
| **L1056–1074** | `[45396456, 64721287)` | **19.3 MB** | payload **server** → gzip 16,909,211 B → **91,051,776 B integrated-server JS** |
| L1075 | `[64721409, 64722480)` | 1 KB | payload **wasm** → 2,072 B hand-written "gaius hotpath" module |
| **L1076–1135** | `[64722610, 127183721)` | **62.5 MB** | payload **vanilla** → gzip 54,653,417 B → **86,439,214 B `GAIUSVP1` asset pack** |
| L1136–1429 | `[127183765, 127314130)` | 130 KB | `<script data-gaius-portable="1">`: L1139 worker source (one ~100 KB JSON-escaped line), decoders L1146–1227, bridge patch + `setInterval(…,10)` L1281–1342, payload kick-off L1344–1427 |
| L1430–4004 | `[127314150, 127437406)` | 123 KB | launcher: boot, asset-pack loader, FPS HUD, GL diagnostics monkey-patches (L2996–3997) |
| L4005–4012 | `[127437460, 127437764)` | 0.3 KB | `data-gaius-storage-profile="v2"` |
| L4013–4798 | `[127437782, 127471770)` | 34 KB | TeaVM module load, `main()` start, filesystem/lease |
| L4799–4877 / L4878–5124 | | 3.3 KB / 12.8 KB | misc launcher glue |
| L5125–5409 | `[127487981, 129861691)` | 2.37 MB | `<script data-gaius-boot-art="v2">`: splash animation. L5163 `AMJ_STRIPS` (4 WebP data-URIs, 2.04 MB on one line), L5164 studios WebP (43 KB), L5165 `AMJ_SOUND` OGG (278 KB) |
| L5410–9469 | `[129861740, 130068884)` | 207 KB | `<script data-gaius-shader-packs="v1">`: a shader-pack engine on top of WebGL2 that wraps GL entry points and `requestAnimationFrame` |
| L9470–10360 | `[130068934, 130119115)` | 50 KB | `<script data-gaius-client-extras="v1">`: voice-chat UI, recorder, integrated-server worker pool (L10308), several `setInterval`s |

About **127.3 MB (97.8%)** of the file is the five payloads. **2.37 MB** is base64 data-URIs (5 WebP, 1 OGG, 2 PNG).
The executable wrapper JS and CSS is only about **600 KB**. No base64 runs exist outside data-URIs. The payloads use a
custom **base122** encoding (`data-gaius-enc="122"`), not base64.

### 1.2 What the payloads really are

| Payload | DOM text (chars) | In-DOM size (UTF-16) | gzip | Decompressed | Identity |
|---|---:|---:|---:|---:|---|
| classes | 44,021,430 | ≈ 88.0 MB | 39.7 MB | **152.2 MB** | TeaVM **WASM-GC** client: 276,073 functions, 130,008 types |
| server | 18,746,369 | ≈ 37.5 MB | 16.9 MB | **91.1 MB** | TeaVM **JS** integrated server (coroutine transform), run in a Worker |
| vanilla | 60,575,038 | ≈ 121.2 MB | 54.7 MB | **86.4 MB** | `GAIUSVP1` pack: u32 index length + 1.68 MB JSON index + 23,345 files |
| wasmrt | 9,224 | 18 KB | 8.3 KB | 36 KB | TeaVM `wasm-gc-runtime/runtime.ts` |
| wasm | 1,033 | 2 KB | 0.9 KB | 2 KB | `gaius_shift_indices` / `gaius_repack_interleaved` / `gaius_unpack_bit_storage` |

**Total decompressed: about 330 MB of code and data shipped in a 130 MB HTML file.**

The two-byte "illegal value" characters of base122 decode to U+0080–U+027F. So every payload string holds
non-Latin-1 characters, and Blink/V8 must store it as **16-bit** strings: 2 bytes per character in the DOM.

### 1.3 The game inside

From the 276,180-entry function-name table, the client is **modern Minecraft Java** (Mojang mappings,
`com.mojang.blaze3d.opengl.*`, `net.minecraft.server.jsonrpc`, copper golem animations, so 1.21.x-era) running **Fabric** with:
Sodium (`net.caffeinemc.mods.sodium`), Lithium, Sodium Extra, Reese's Sodium Options, ImmediatelyFast, MoreCulling,
Litematica + malilib (4.6 MB of code), Simple Voice Chat (concentus Opus, 1.4 MB), ModMenu, AppleSkin, PvP Optimizer
(kill animations), Chat Heads, Walksy, XP-bottle optimizer, and a large `dev.gaius.browser.*` layer (settings
screens, render scheduler, packet scheduler, chunk regions, Eagler skins, cosmetics, waypoints, "mini mods").

Code size by area in `classes.wasm` (bytes of function bodies):

| Area | Functions | Code |
|---|---:|---:|
| `net.minecraft.world.level` | 47,457 | 6.41 MB |
| `net.minecraft.world.entity` | 31,676 | 6.13 MB |
| `teavm@initializer` (**one** function) | 1 | 4.71 MB |
| `net.minecraft.client.gui` | 19,753 | 3.32 MB |
| `net.minecraft.client.renderer` | 11,159 | 2.93 MB |
| Litematica + malilib | 14,061 | 4.63 MB |
| `net.minecraft.util.datafix` | 8,542 | 2.54 MB |
| all `<clinit>` static initialisers | 32,767 | 6.72 MB |
| TeaVM interface `@isSupertypes` checks | 14,172 | 1.09 MB |
| `teavm@initReflection` (**one** function, 64,792 `struct.new`) | 1 | 0.81 MB |
| server-side classes reachable from client (`net.minecraft.server.*`, levelgen) | 16,981 | 4.16 MB |

The 4.16 MB of server-side classes in the client module is not a second integrated server. Only 6
`MinecraftServer` methods are present, and there is no tick loop. It is code reached through world creation, pack
selection, command suggestions and datafixers. It costs download, compile and memory, but not per-frame time.

**Non-finding worth recording:** `java.util.function.Function@isSupertypes` (#1743, 137 KB) and similar functions
look alarming, but they are a balanced binary search over class-tag ranges (`local.get $tag; i32.const 48167; i32.lt_s; if …`),
about 13 comparisons per interface cast. They cost code size, not frame time.

### 1.4 The boot pipeline (HTML:L1143–1427)

```
<script type="application/x-gaius-payload">  ← 127 MB of base122 text, parsed into DOM Text nodes (UTF-16)
        │  payloadBlob(name)  L1199: element.textContent → element.remove() → text.split("\n")
        ▼
compressedBlob122(chunks)      L1146: per 1 M-char chunk: new Uint8Array(len*2), 7-bit unpack, subarray
        │                      yields setTimeout(0) every 4 chunks; Blob(parts,"application/gzip")
        ▼
decompress(name)               L1214: blob.stream().pipeThrough(DecompressionStream("gzip")) → Response.blob()
        │                      → new Blob([decompressed], {type})
        ▼
URL.createObjectURL(...)       L1415–1425: __gaiusClassesUrl, __gaiusWasmRuntimeUrl, __gaiusHotpathWasmUrl,
                               __gaiusSingleplayerWorkerUrl, __gaiusSingleplayerServerGzipUrl
        ▼
WebAssembly.instantiateStreaming(fetch(blobURL))  L1622 (fallback: instantiate(arrayBuffer) L1625)
```

Three payloads begin decoding **concurrently** at script-evaluation time: vanilla (`L1344`), server (`L1350`), and
classes + wasm + wasmrt (`L1410–1417`). They interleave through their `setTimeout(0)` yields, so their transient buffers
overlap in memory. Section 6 quantifies the peak.

---

## 2. Executive summary

**Why it lags.** The whole game, including what desktop Minecraft would put on worker threads, runs **on one browser
thread**. That thread also runs about 157 timer callbacks per second of page UI, and every graphics call pays several
WASM→JS crossings plus a large OpenGL emulator before it reaches WebGL.

**Why it is unstable.** Boot allocates an estimated **0.7–1.0 GB** transiently. The decode peak alone is ≈620 MB: the HTML
buffer, plus 247 MB of payload text held as UTF-16, plus 247 MB of scratch buffers sized 2.22× too large. Then **300+ MB stays live** for the session: a pinned 152 MB wasm Blob, an 86 MB asset pack,
module wire bytes including a 50.7 MB name table, and a sound cache that grows without bound. Low-RAM devices crash, and
every major GC on bigger ones is long.

### The 12 root causes that matter most

| # | Root cause | Evidence | Effect |
|---|---|---|---|
| 1 | Chunk meshing on the main thread with a **3–12 ms per frame** budget | JSBody `BrowserRenderScheduler::adaptiveFrameWorkBudgetMillis` (`meshMinMs 3`, `meshMaxMs 12`); `#16848` 6 ms / 3 ms fallback; `Thread::start` → `Fiber` (C-1, C-2) | frame spikes while moving; the classic "lags when I walk" |
| 2 | **No Sodium renderer** in the build (menu only); vanilla `SectionCompiler`/`SectionRenderDispatcher` | 0 `RenderSectionManager`/`ChunkBuilder` functions (R-2) | heavier meshing and draw path than players expect |
| 3 | GL calls cross WASM→JS **4–25×** each; **61%** of the bridge's crossings are identity no-ops | `BrowserOpenGL::*` import counts; `wasmrt` `imports.teavmJso[name] = identity` (R-1) | ≈0.3–3 ms per frame of pure call overhead |
| 4 | Integrated server uses **BigInt for every `long`** + TeaVM coroutine state machines | `server.js:13–17` (`BM=(a,b)=>BigInt.asIntN(64,a+b)` …), 529,416 `$p=` (G-1, G-2) | low TPS, slow chunk generation and light, pop-in |
| 5 | **Loopback packets are zlib-compressed** (threshold 256), inflated with pure-Java jzlib on the main thread | `server.js:187241` `network-compression-threshold=256`; `BrowserCompressionDecoder` + `com.jcraft.jzlib` (C-4) | wasted CPU on both threads per chunk packet |
| 6 | Frame pacing: rAF → MessageChannel hop, `gl.flush()` + 3-fence pacer polling on 2 ms timers (≥4 ms clamp, ≤250 ms) | JSBody `BrowserGlfw::scheduleFrameYield` (R-6, R-7) | uneven frame times, +1 frame of input latency |
| 7 | Auto-resolution cannot go below 1.0×, and auto-DPR targets 120 fps | `HTML:L1820`, `L1543`; resolver `clamp(…,1.0,3.0)` on `minDpr` (R-11) | GPU-bound machines get no automatic relief |
| 8 | Sounds decoded by **pure-Java JOrbis** on the main thread, on first play, cached forever and duplicated JS-side | `#68604 SoundBufferLibrary::lambda$getCompleteBuffer$0`; `BrowserOpenAL::bufferDataJs`; 0 `preload` (L-6) | hitch on every new sound; up to ≈1 GB of PCM if everything is heard |
| 9 | CPU shadows of GPU buffers (cap **1 GB** by default, `HTML:L1564–1572`) with **synchronous `getBufferSubData`** readbacks; base-vertex emulation via CPU index rewriting | JSBody `initializeJs` / `initializeDrawCompatibilityJs` (R-3, R-4) | random 1–20 ms stalls |
| 10 | Boot decodes three payloads **concurrently** into **2.22×** over-sized scratch buffers while 247 MB of UTF-16 text is pinned | `HTML:L1146–1178`, `L1151`, `L1170`, `L1344`, `L1350`, `L1410` (M-1, M-2) | ≈620 MB decode peak → OOM on low-RAM devices |
| 11 | Big resident leftovers: unrevoked 152 MB wasm Blob URL, 86.4 MB asset pack, 50.7 MB name section, 33 MB data section twice | `HTML:L1415`, `L1511`; sections (M-3, M-5, M-6) | longer GCs, OOM later in session |
| 12 | Page-side timer storm and always-on telemetry | 14 `setInterval`s incl. **10 ms forever** at `HTML:L1342`; 545 GL stat keys (L-1, C-5, R-8) | constant main-thread interruptions |

### What to do first (gain ÷ effort)

1. **A few lines of wrapper JS** (§8.1 patches A and B) cap meshing spikes, stop the timer-driven pacer, let the
   auto-scaler drop to 0.5× render scale, and stop the 100 Hz poller. Expect the biggest perceived smoothness gain for the least work.
2. **Boot-memory patch** (§8.1 patch B): exact-size single-buffer base122 decode, sequential decoding, server payload deferred
   to singleplayer start, and revoking the wasm Blob URL. Peak boot memory drops by an estimated 300–400 MB.
3. **Build flags:** strip the WASM `name` section (−50.7 MB raw / −7.84 MB gzip), elide TeaVM identity `wrap`/`unwrap`
   (R-1), set `network-compression-threshold=-1` (C-4), and trim the asset pack (−5.1 MB locales, −0.85 MB duplicates,
   server-only data off the client).
4. **Structural:** compile the integrated server to WASM-GC (G-1); decode audio natively and keep it JS-side (L-6); run the
   frame inside rAF (R-7); bake base-vertex into indices (R-3); then move meshing to a worker or the client to an
   OffscreenCanvas worker (C-6).

---

## 3. WebGL rendering, draw calls, state, shader and buffer uploads

### 3.0 How a GL call actually reaches the GPU

The Java renderer (`com.mojang.blaze3d.opengl.*`) calls LWJGL-shaped methods on `org.lwjgl.opengl.BrowserOpenGL`.
Those are compiled into the WASM module, and every one of them ends in one or more **imports**:

```
Java GlStateManager._glBindBuffer
  └─ classes.wasm #2512 org.lwjgl.opengl.BrowserOpenGL::bindBuffer   (body @8802243, 165 B)
       global.get BrowserOpenGL::<jsbody fn>      ; JS function created at startup by teavmJso.createFunction2
       call teavmJso.wrapInt   ×4                 ; identity (wasmrt: imports.teavmJso[name] = identity)
       call teavmJso.callFunction2 ×2             ; new Function("return function(fn,a,b){try{return fn(a,b)}catch…}")
       call teavmJso.callFunction0 ×1
       call teavmJso.unwrapInt ×1                 ; identity
            └─ JSBody BrowserOpenGL::bindBufferJs → window.__gaiusGL state machine → gl.bindBuffer(...)
```

The JS side is not a thin shim. `JSBody BrowserOpenGL::initializeJs` is **54,057 characters** and builds
`window.__gaiusGL`, an OpenGL-on-WebGL2 emulator with VAO emulation, logical vs physical element buffers,
CPU buffer shadows, base-vertex emulation, texture-buffer emulation and GUI scissor repairs. The other
`initialize*Js` bodies add the draw fast path, fences, uniform caches and more. Much of it is careful work, but it sits on
the hottest path in the program.

---

### R-1 · Every GL call makes 4–25 WASM→JS crossings, and 61% of them are no-op identity calls · *confirmed*

**Where:** the whole `org.lwjgl.opengl.BrowserOpenGL::*` family. Static import call sites per function, from the
disassembly-derived `funcstats.tsv`:

| Function | import calls | of which identity `wrapX`/`unwrapX` |
|---|---:|---:|
| `#2512 BrowserOpenGL::bindBuffer` | 8 | 5 |
| `#5471 BrowserOpenGL::bindTexture` | 7 | 4 |
| `#69841 BrowserOpenGL::useProgram` | 4 | 2 |
| `#7267 BrowserOpenGL::bindVertexArray` | 4 | 2 |
| `#17431 BrowserOpenGL::uniform1i` | 8 | 5 |
| `#6116 BrowserOpenGL::texParameteri` | 14 | 9 |
| `#17152 BrowserOpenGL::viewport` | 7 | 5 |
| `#69018 BrowserOpenGL::texSubImage2D` | 25 | 20 |
| `#5648 BrowserOpenGL::uploadBytes` | 15 | 6 |
| **all 32 BrowserOpenGL functions with imports** | **283** | **173 (61%)** |

Module-wide there are 17,286 static import call sites, and 2,225 of them (13%) are identity wrappers.

**Root cause.** TeaVM's WasmGC JSO lowering emits a real call to `teavmJso.wrapInt`/`unwrapInt` and the others for every
primitive crossing the JS boundary. The runtime then binds all of them to `identity` (`wasmrt.bin` ~L752–766:
`for (const name of ["wrapByte", … "unwrapDouble"]) imports.teavmJso[name] = identity;`). Each is still a full
WASM→JS import transition, which V8 cannot inline for a generic JS import. Every `callFunctionN` is a further
transition into a `try/catch` trampoline, which then calls the JSBody, which then calls `gl.*`.

**Impact (estimate).** A WASM→JS import call costs about 10–40 ns on desktop V8 and 3–5× more on low-end ARM. A frame with
3,000–8,000 GL calls (vanilla renderer, GUI, entities, text) at ~6–10 crossings each is **20k–80k crossings per frame,
about 0.3–3 ms of pure overhead per frame** before any GL work. Identity calls are 61% of the GL bridge's crossings, so
eliding them alone recovers most of that.

**Fixes**
1. *Build-config (TeaVM patch, high value, low risk).* In the WasmGC JSO intrinsic generator, emit nothing for primitive
   `wrap*`/`unwrap*` of `int/float/double/boolean`. For `boolean`, emit `i32.ne 0` where the JS side expects a number. They
   are already identity at runtime, so behaviour cannot change.
2. *Java-source (biggest win).* Replace call-per-GL-op with a **command buffer**. `BrowserOpenGL` writes
   `(opcode, args…)` into an `int[]`/linear-memory ring, and one `@JSBody flush(ptr,len)` per render pass decodes it in a tight
   JS `switch`. That turns about 30k crossings per frame into tens. The emulator in `__gaiusGL` stays as it is; only the
   transport changes.

---

### R-2 · The "Sodium" in this build is only its settings menu. Terrain uses the vanilla section renderer · *confirmed*

**Where:** code inventory of `classes.wasm`. The only `net.caffeinemc.mods.sodium.*` functions present are GUI and config:
`client.gui.widgets` (389 functions, 111 KB), `client.gui.options`, `client.config.builder`, `VideoSettingsScreen` and so on.
There are **zero** functions matching `RenderSectionManager|ChunkBuilderMeshingTask|OcclusionCuller`. Terrain is built by
vanilla `#64060 net.minecraft.client.renderer.chunk.SectionCompiler::compile` (9,085 B), scheduled by
`#10305 SectionRenderDispatcher::runTask` and `#72073 LevelRenderer::compileSections`, paced by
`dev.gaius.browser.BrowserRenderScheduler`, and drawn through `dev.gaius.browser.BrowserChunkRegions` ranges
(`JSBody BrowserChunkRegions::multiDrawRangesJs`).

**Why it matters.** Players will reasonably assume the Sodium options do something to the renderer. Sodium's real wins
(compact vertex format, region arenas, graph-based occlusion culling, fewer state changes) are absent. Vanilla 1.21's
renderer is much heavier per section. Lithium (server and game logic) and MoreCulling *are* present.

**Fix.** *Java-source / build.* Either port Sodium's renderer (`RenderSectionManager`, `ChunkBuilder`, `DefaultChunkRenderer`)
through the same `BrowserOpenGL` layer, or relabel the menu. As a near-term stopgap, cut vertex bandwidth in the vanilla path:
use packed `SHORT` positions and `UNSIGNED_BYTE` normals, the same compact format idea Sodium uses.

---

### R-3 · Base-vertex draws usually fall back to CPU index rewriting and per-draw cache lookups · *confirmed in code; how often it triggers is inferred*

**Where:** `JSBody BrowserOpenGL::initializeDrawCompatibilityJs` → `__gaiusGL.drawElementsWithBaseVertex` and
`__gaiusGL.cacheShiftedIndexBuffer`.

```js
const extension=this.baseVertexExtensionChecked?this.baseVertexExtension:this.getBaseVertexExtension();
if(extension&&extension.drawElementsInstancedBaseVertexBaseInstanceWEBGL){ … return; }
…
const shiftedIndex=this.cacheShiftedIndexBuffer(vao,type,off,count,base);   // CPU-shifted copy of the index range
```

`getBaseVertexExtension()` asks for `WEBGL_draw_instanced_base_vertex_base_instance`. That is a **draft** WebGL extension,
and mainstream browsers generally do not expose it without flags (inferred: there is no browser here to check). So every
draw with `baseVertex != 0` takes the emulation path:
- On a miss, the index range is read from the **CPU shadow** of the element buffer, which may be rebuilt by a synchronous
  `gl.getBufferSubData` readback (see R-4). It is shifted (partly via the hotpath WASM `gaius_shift_indices`) and uploaded
  into a new GL buffer. A first-time GUI or entity batch therefore costs a CPU copy plus an upload.
- On a "hit", the code does a per-VAO 64-entry `fastCache` Map lookup keyed by an FNV hash. When that misses, it builds a
  **string key per draw**: `(elementBuffer|0)+':'+version+':'+(type|0)+':'+start+':'+length+':'+base`. If more than 64
  distinct ranges are drawn from one VAO per frame, the fast cache is **cleared wholesale**
  (`if(!fastCache.has(fastKey)&&fastCache.size>=64)fastCache.clear();`). It then thrashes every frame, and every draw pays a
  string concatenation, a `Map` lookup and garbage. `trimShiftedIndexCache(0)` also runs on every call.

**Fixes.** *Java-source:* bake the base vertex into the indices when the mesh is uploaded. Blaze3D already knows
`baseVertex` at `RenderPass.drawIndexed` time for its sequential index buffers. Then draw with `baseVertex == 0`, which takes
the zero-cost branch at the top of `drawElementsWithBaseVertex`. *Wrapper-JS:* replace the 64-entry clear-all policy with
an LRU (or size it at 1024), and key the slow map by a numeric hash rather than a string.

---

### R-4 · Up to **1 GB** of CPU "shadow" copies of GPU buffers, filled by synchronous `getBufferSubData` · *confirmed*

**Where:** `JSBody BrowserOpenGL::initializeJs`: `maxTotalBufferShadowBytes` (fallback `64*1024*1024`),
`maxSingleBufferShadowBytes` (`16*1024*1024`), `ensureBufferShadow`, `crossKindBufferCopy`, `shadowBufferSubData`.
**The launcher overrides those fallbacks.** At `HTML:L1564–1572` it sets
`window.__gaiusMaxSingleBufferShadowBytes = Math.min(256, Number(urlParams.get("singleShadowMB")) || 256) * 1024 * 1024`
and `window.__gaiusMaxTotalBufferShadowBytes = Math.min(1024, Number(urlParams.get("totalShadowMB")) || 1024) * 1024 * 1024`.
`maxTotalBufferShadowBytes()` reads `__gaiusMaxTotalBufferShadowBytes` when it is set, so the **effective default caps are
1024 MB total and 256 MB per buffer**. On a 4 GB device that cap is far larger than the memory actually available. Passing
`?totalShadowMB=0` does not help: `0 || 1024` gives 1024. *(An earlier revision of this report said "64 MB". That is the
JSBody fallback, which the launcher overrides.)*
Shadows are triggered by `markBufferShadowRequired(…, 'cross-kind-copy-source' | 'misaligned-attrib-binding' |
'texture-buffer' | 'base-vertex-index')`.

```js
const copy=new Uint8Array(actual);
…
gl.getBufferSubData(gl.COPY_READ_BUFFER,0,copy);      // synchronous GPU→CPU readback
```

**Root cause.** WebGL2 forbids binding one buffer to both element and non-element targets. It has no texture buffers, and it
rejects some attribute alignments that desktop GL accepts. The emulator handles all three by keeping a CPU copy of the buffer,
and when that copy is missing it reads the buffer back from the GPU. `getBufferSubData` without a fence **forces a full
pipeline flush and waits for the GPU**. That costs anywhere from about 1 ms to tens of ms, and it shows up as a single
"random" long frame. Every later `bufferSubData` on a shadowed buffer also pays for a second CPU copy
(`bufferSubDataJs` → `shadowBufferSubDataForTarget`).

**Fixes.**
1. *Java-source:* never copy between element and array buffers. Allocate index storage separately. Emit vertex formats
   whose attribute offsets and strides are multiples of 4, which removes `misaligned-attrib-binding` and lets the
   `gaius_repack_interleaved` path retire.
2. *Wrapper-JS:* if a readback is truly needed, do it asynchronously: `fenceSync` → poll `getSyncParameter` across frames →
   `getBufferSubData`. Never read back mid-frame.
3. *Wrapper-JS:* expose `stats.bufferShadowReadback*` in the perf HUD so regressions are visible.

---

### R-5 · Texture-buffer emulation reallocates the texture and copies the whole buffer each time it changes · *confirmed*

**Where:** `JSBody BrowserOpenGL::texBufferJs` (4,665 chars).

```js
const width=Math.max(1,Math.min(4096,texels)); const height=Math.max(1,Math.ceil(texels/width));
const padded=new Uint8Array(paddedLength);                    // full padded CPU copy
…
gl.texImage2D(gl.TEXTURE_2D,0,webInternalFormat,width,height,0,webFormat,webType,upload);  // re-specifies storage
```

There is an "unchanged" skip keyed on buffer version. Any write to the buffer, though, causes a full-size padded copy and a
`texImage2D` that **re-specifies the texture's storage**, which costs a driver allocation and possibly a GPU sync. That is in
addition to the buffer shadow from R-4.

**Fix.** *Wrapper-JS.* Allocate once with `texStorage2D(…, 4096, maxRows)` and update only the dirty texel rows with
`texSubImage2D`, reading straight from the shadow with a `subarray` and no padding copy. Pad only the final partial row.

---

### R-6 · The GPU pacer flushes every frame and can stall a frame start for up to 250 ms on 4 ms timer ticks · *confirmed*

**Where:** `JSBody org.lwjgl.glfw.BrowserGlfw::scheduleFrameYield(hidden, interval, resume)`, the client frame driver.

```js
const gaiusFence=gaiusGpuContext.fenceSync(gaiusGpuContext.SYNC_GPU_COMMANDS_COMPLETE,0);
if(gaiusFence){ gaiusGpuContext.flush(); gaiusGpuPacer.fences.push(gaiusFence); }
while(gaiusGpuPacer.fences.length>3){ gaiusGpuContext.deleteSync(gaiusGpuPacer.fences.shift()); }
if(gaiusGpuPacer.fences.length===3)gaiusGpuBehind=gaiusGpuPacer.fences[0];
…
const gaiusPoll=()=>{ … if(gaiusGpuReady()||gaiusWaited>=250){ … resume(); } else { setTimeout(gaiusPoll,2); } };
```

**Root cause.** The pacer keeps the CPU at most 3 frames ahead of the GPU, which is a reasonable goal. But:
(a) it calls `gl.flush()` every frame, which forces command submission earlier than the browser would;
(b) when the GPU is behind it polls with `setTimeout(…,2)`. Browsers clamp nested timeouts to ≥4 ms and coalesce them, so
the next frame starts 4–8 ms late in **quantised steps**, for up to **250 ms**;
(c) the browser's compositor already applies backpressure on WebGL canvases, so the two mechanisms fight. Together these
produce *uneven* frame pacing: frames alternate between on-time and 4–8 ms late, which is exactly what "laggy but the FPS
counter says 60" feels like.

**Fix.** *Wrapper-JS, inside the JSBody (rebuild) or by overriding `window.__gaiusGpuPacer`.*
Default `gpuPacing` off (`?gpuPacing=0` already exists). Or keep 2 fences and check `getSyncParameter` **once per rAF**
instead of on timers. Drop the explicit `flush()`.

---

### R-7 · The frame runs in a MessageChannel task *after* the rAF callback returns, not inside it · *confirmed*

**Where:** same JSBody, vsync branch:

```js
watchdog=setTimeout(()=>finish('watchdog'),100);
requestAnimationFrame(timestamp=>{ noteRaf(timestamp); if(resumed)return; … postTask(); });   // postTask → MessageChannel.postMessage
```

The game's frame (`resume()`) executes in a **separate macrotask** after rAF. GL commands issued outside the rAF callback
miss that frame's commit window more often, which adds up to one frame of input-to-photon latency and makes vsync pacing
irregular. Each yield also allocates about eight closures (`noteRaf`, `gaiusGpuReady`, `gaiusResumeWhenGpuReady`,
`retireMessageChannel`, `detachMessageTask`, `finish`, `postTask`, the rAF arrow), a `Map` entry and a 100 ms watchdog
`setTimeout`/`clearTimeout` pair.

**Fix.** *Java-source + JSBody.* Resume the Java fiber **synchronously inside the rAF callback**. TeaVM fibers can be resumed
from any JS callback, and the MessageChannel hop exists only to escape the rAF call stack. Hoist the closures to module scope
and keep one watchdog timer re-armed with a timestamp check rather than a new `setTimeout` per frame.

---

### R-8 · Always-on GL telemetry on the hot path: 545 counter keys and 205 global lookups · *confirmed*

**Where:** across the GL JSBodies. 545 distinct `stats.*` keys are written on `window.__gaiusGLStats`, there are 205
`window.__gaiusGLStats` lookups, and only 26 `hotPathTelemetryEnabled` gates. Examples on every buffer upload:
`state.noteBufferUpload(...)` updates 6–9 counters unconditionally (`JSBody initializeGpuHotPathJs`). `bufferSubDataJs` calls
it on every `glBufferSubData`.

**Root cause.** An object that has hundreds of properties added dynamically falls back to V8 **dictionary mode**. Every
`stats.x=(stats.x||0)+1` then becomes a hash lookup plus a store through a global (`window.`) property access. It costs about
20–60 ns each. That is not catastrophic, but it is pure overhead multiplied by every draw and upload, and it also keeps a
large mutable object live for the GC.

**Fix.** *Wrapper-JS / JSBody.* Read one `const T = !!window.__gaiusTelemetry` once at init and wrap every counter in `if (T)`.
For the always-wanted counters, use a preallocated `Float64Array` with fixed indices.

---

### R-9 · Shader-pack mode wraps 33 WebGL2 prototype methods and `requestAnimationFrame`, and allocates three objects per draw · *confirmed (only active when a pack is stored or wanted)*

Draw interception, `HTML:L9041–9044`:
```js
for (const name of ["drawElements", "drawArrays", "drawElementsInstanced", "drawArraysInstanced", "drawRangeElements"]) {
  wrap(name, function (o, ...args) { const gl = this; return intercept(gl, () => o.apply(gl, args), () => () => o.apply(gl, args), name === "drawElements" ? args : null); });
}
```
Every draw allocates a rest-args array and two closures before it reaches the `__gaiusGL` emulator underneath. At 2,000–5,000
draws per frame, that is 6k–15k short-lived objects per frame from this line alone.

**Where:** `HTML:L5410–9469`. The gate is at `HTML:L7231`:
`if ((!files && !globalThis.__gaiusIrisWanted) || !TR || …) return;`. Wrappers are installed on
`WebGL2RenderingContext.prototype` (`HTML:L7234`) at L7278–7430 (`createShader … bindTexture`), L9010 `clear`,
L9028 `blitFramebuffer`, L9041 the draw family and L9046 `getExtension`. The rAF override is at `HTML:L8689–8690`:

```js
const origRaf = window.requestAnimationFrame.bind(window);
window.requestAnimationFrame = cb => origRaf(t => { if (phase !== "idle" && phase !== "done" && lastGl) endWorld(lastGl); phase = "idle"; return cb(t); });
```

When active:
- `bufferData`/`bufferSubData` (L7368–7395) take the generic path. Each call builds an argument array
  (`[target, dstOffset, data, srcOffset, length].slice(0, arguments.length - 1)`) and `o.apply`, and **every UBO write is
  mirrored into a CPU copy** (`copy.set(bytes.subarray(...))`).
- `texImage2D` uses `(...a)` rest parameters.
- Every rAF callback in the page (the game's frame yield, the FPS HUD, the boot art) gets an extra closure per frame.
- This is a second emulation layer stacked on top of `__gaiusGL`.

**Fix.** *Wrapper-JS.* Give `bufferData`/`bufferSubData`/`texImage2D` fixed-arity fast paths for the common 3- and 5-argument
forms. Mirror UBO data only for blocks the pack actually reads, which `classify()` already knows. Install the rAF hook only
on the game's own callback, not globally.

---

### R-10 · Diagnostic URL modes are catastrophic if enabled · *confirmed (off by default)*

`?diag=1|forcefrag|vertexfrag|texfrag` (`HTML:L2795`, `L3077–3081`) installs `installWebGLStats`. It re-wraps
`texImage2D/texSubImage2D/bufferData/bufferSubData/getError`, the draw calls, and `readPixels` probes (`HTML:L3477`, `L3493`,
`L3918`, `L3929`), which stall the GPU per draw. It also pushes unbounded sample arrays. `?diag=texttrace…` (L2797–2800)
wraps the draws again. `?glErrors=1` makes `JSBody BrowserOpenGL::getError` call the real `gl.getError()`, another
synchronous round trip. All of these are correctly **off by default**: `getError` returns `0` unless the flag is set.
**Make sure no shared link, bookmark or launcher passes them.**

---

### R-11 · Resolution: DPR is capped at 1 and the auto-scaler can never go below 1.0 · *confirmed*

- `JSBody BrowserGlfw::createCanvas`: `pixelRatio = Math.min(devicePixelRatio||1, 1)` when no resolver is installed. The
  context is created with good attributes: `{alpha:false, antialias:false, depth:true, stencil:true,
  powerPreference:'high-performance', preserveDrawingBuffer:false}` (`?preserveDrawingBuffer=1` would hurt).
- `HTML:L1820 maybeDegradeResolutionForFps()` lowers `__gaiusMaxDpr` in steps of 0.25, but never below
  `__gaiusWorldMinDpr || 1.0`, and the default max is also `1.0`. **Auto-scaling is therefore a no-op on standard displays.**
- `targetFps` defaults to **120** (`HTML:L1543`) whatever the display rate, so on 60 Hz screens
  `lowTarget = max(45, min(84, 100)) = 84` and every second counts as "low".
- The pixel-ratio resolver (JSBody that defines `window.__gaiusResolvePixelRatio`) **clamps `minDpr` to [1.0, 3.0]**:
  `const minDpr=clamp(inWorld?Number(window.__gaiusWorldMinDpr)||…||1.0:…,1.0,3.0);`. The only route below 1× is the user
  render scale: `const renderScale=userScale>=0.25&&userScale<1?userScale:1; return clamp(Math.min(raw,maxDpr),minDpr,3.0)*renderScale;`.
  Setting `__gaiusWorldMinDpr` below 1 therefore does nothing.

**Fix.** *Wrapper-JS.* In `maybeDegradeResolutionForFps` (`HTML:L1820`), once `__gaiusMaxDpr` has reached its floor, step
`window.__gaiusUserRenderScale` down (1 → 0.875 → 0.75 → 0.625, floor 0.5) and back up on recovery, then call
`__gaiusApplyCanvasResolution(innerWidth, innerHeight, true)` as the function already does (patch in §8.1). Derive
`targetFps` from the measured rAF interval (`frameBudget.refreshMillis` already exists). This is often the single biggest
FPS gain on fill-rate-bound GPUs (integrated graphics, Chromebooks). The proper long-term fix is to let the resolver's
clamp floor go below 1.0 (rebuild).

### R-12 · Smaller rendering items

- `__gaiusApplyCanvasResolution` (JSBody) assigns `c.width`/`c.height` **even when unchanged**
  (`const changed=…; c.width=framebufferWidth; c.height=framebufferHeight;`). Assigning a canvas dimension, even to the same
  value, can reset or reshape the drawing buffer in some engines. Guard it with `if (changed)`. *(inferred impact)*
- Consider `desynchronized: true` in the context attributes for lower latency on supported platforms. Test carefully, because
  it can tear. *(inferred)*
- `JSBody BrowserChunkRegions::multiDrawRangesJs` allocates a fresh `{firsts,counts,n,first,count}` object per region per
  frame. Reuse one object.
- The `drawElementRanges` loop falls back to N separate `drawElements` calls when `WEBGL_multi_draw` is missing, and some
  browsers do not expose it. Sorting regions to merge adjacent ranges before the loop reduces call count on those browsers.
- Positive: `executeDraw` (`JSBody initializeDrawFastPathJs`) caches attribute preparation by "draw generation", tracks
  colour-mask and capability bits, and uses `WEBGL_multi_draw` when present. The per-draw logic is not wasteful by itself.
  Its cost is the call path into it (R-1).

---

## 4. Per-frame and per-tick allocations, boxing, and GC stutter

There are three heaps:
1. **The client WASM-GC heap.** Java objects are V8 GC structs and arrays, collected by the same V8 GC as JS.
2. **The page's JS heap**, used by the wrapper and the JSBodies.
3. **The server Worker's JS heap**, where TeaVM's JS backend lives.

A major GC pause on the main thread scales with the *live* size of heaps 1 and 2 together, so §6's memory findings are also
stutter findings.

### G-1 · The integrated server represents every Java `long` as a heap-allocated BigInt · *confirmed*

**Where:** `server.js:13–17`, the TeaVM long helpers:

```js
Bj=val=>BigInt.asIntN(64,BigInt(val|0)),                       // int → long
HU=val=>/*gaius-java-finite-long-cast*/BigInt.asIntN(64, …),   // double → long
BM=(a,b)=>BigInt.asIntN(64,a+b),   Ev=(a,b)=>BigInt.asIntN(64,a -b),
CK=(a,b)=>BigInt.asIntN(64,a^b),   CZ=(a,b)=>BigInt.asIntN(64,a<<BigInt(b&63)), …
```

Static call-site counts in `server.js`: `Bj(` 15,623 · `BM(` 6,071 · `CK(` 2,523 · `Ev(` 1,151 · `ER(` 1,084 · `HU(` 506.

**Root cause.** TeaVM's JS backend maps Java `long` to BigInt. In V8, **every BigInt arithmetic result is a fresh heap
object**, and `BigInt.asIntN(64, …)` allocates again. Minecraft's server is built on `long`:
- packed `BlockPos.asLong` / `ChunkPos.toLong` / `SectionPos.asLong` keys in fastutil `Long2Object` maps;
- the light engine's long queues;
- the chunk ticket system;
- `LegacyRandomSource`/`Xoroshiro` RNG (several long multiply/xor/shift operations per random number);
- `gameTime`/`dayTime`, `System.nanoTime()` (`HU(performance.now()*1000000.0)`), and worldgen seeds and noise.

Each of those operations becomes 1–3 allocations plus a BigInt operation that is roughly 20–100× slower than a number
operation.

**Impact.** World generation, lighting and entity AI in the worker are dominated by allocation and BigInt arithmetic. The
worker's young-generation GCs run continuously. The visible symptoms are low server TPS (mob and block-update lag,
rubber-banding) and slow chunk delivery (pop-in at the render-distance edge). It does not block the client's frame directly
because it is in a Worker.

**Fix (largest server-side win).** *Build-config.* Compile the integrated server with the **same TeaVM WasmGC backend as the
client**. `long` becomes native `i64` and there are no BigInts. The client module already exports
`BrowserIntegratedServerMain` hooks (`classes.wasm #28197–28204 …$exported$N`), so the plumbing for a WASM server
exists. Run it in the existing Worker. That also removes G-2's `$p` overhead and shrinks the 91 MB JS.

### G-2 · TeaVM coroutines: suspension checks and frame saves everywhere · *confirmed*

- **Server JS:** 529,416 `$p=` state assignments and 870 `Fb(); if(L()){break _;}` checkpoints. Each suspendable
  method compiles to `_:while(true){switch($p){…}}`. On suspend, all locals are pushed
  (`O().s(a,b,c,…,$p)`, `server.js` *passim*), and on resume they are popped (`$T.l()` × N). `L()` is
  `()=>{let thread=O();return thread!=null&&thread.isSuspending();}`, a function call after *every* call to a suspendable
  method.
- **Client WASM:** each `java.lang.Thread::start` (`#6959`) → `EventQueue::offerWasmGC` → `Fiber::start` (`#9530`).
  Every `Fiber::suspend` (`#4855`) allocates a `Fiber$PendingCall` and a `Fiber$AsyncCallbackImpl`. Every `Thread.sleep`,
  `Object.wait`, `LockSupport.park` and blocking queue `take` in Netty, the sound engine, the chunk-builder executor or the
  IO pools therefore turns into a fiber switch plus allocations on the **main thread**.

**Fix.** *Java-source.* Remove blocking idioms from per-frame paths. For example, make `SectionRenderDispatcher` run tasks
inline from the scheduler instead of through an executor whose worker fiber parks. *Build-config:* use TeaVM's
`@Async`/non-suspending annotations on hot helpers so they are not marked suspendable.

### G-3 · GL uploads create fresh JS typed-array views on every call · *confirmed*

**Where:** `classes.wasm #5648 BrowserOpenGL::uploadBytes` (1,363 B) and `#7003 BrowserOpenGL::bufferView` (632 B). Each does
`teavmJso.global` ×2 (a constructor lookup by name through `getGlobalName`'s `Map`), `teavmJso.getProperty` ×3
(`memory.buffer`, `byteOffset`, …) and `teavmJso.construct3` ×2, which is `new Uint8Array(buffer, ptr, len)`.
`#21133 bytesSlice` does it again for slices.

**Fix.** *Java-source / JSBody.* Cache one `Uint8Array`, `Int32Array` and `Float32Array` view over linear memory in JS.
Rebuild them only in the `teavmMemory.notifyHeapResized` import, which already exists for exactly this. Then pass
`(ptr,len)` and let JS use `subarray`, or better the 3-argument `bufferSubData(target, off, view, srcOffset, length)` form,
which needs no view at all.

### G-4 · The frame driver allocates a closure graph per frame, and the FPS HUD sorts 4,096 floats every second · *confirmed*

- `JSBody BrowserGlfw::scheduleFrameYield` creates about 8 closures, a `Map` entry and a `setTimeout` on **every frame** (see R-7).
- `HTML:L1891–1948`, a second independent rAF loop (`gaiusFpsTick`). Once per second it runs
  `Array.from(samples.subarray(0, sampleCount)).sort((left, right) => left - right)` (`HTML:L1932`) on up to 4,096 samples
  with a JS comparator. That is a 1–2 ms main-thread spike every second, which reads as a once-a-second micro-hitch.
  Use a 256-bucket histogram or `Float32Array.prototype.sort()` (native, no comparator, no array copy).

### G-5 · Boxing and collection churn in the GL bridge · *confirmed*

`#136667 BrowserOpenGL::mapBufferRange` boxes the GL target through `Integer.valueOf` (outside the −128..127 cache it
allocates a `java.lang.Integer`) and looks it up in a `java.util.HashMap` (`MAPPED_BUFFERS`) per call. The disassembly shows
`struct.new_default java.lang.Integer` on the miss path, plus a `StringBuilder`+`String` built eagerly inside the error branch.
Use a plain `int[]`-indexed table keyed by target enum ordinal.

### G-6 · Positive finding: per-vertex emission is allocation-free

`BufferBuilder::addVertex` (#289) has zero allocation sites. `BufferBuilder::setColor` (#316) and
`BufferBuilder::endLastVertex` (#3552) allocate only on `IndexOutOfBounds`/`IllegalState` and error-message
(`Collectors.joining`) paths. `ModelBlockRenderer::tesselateBlock` (#16872) allocates only on the `CrashReport` path. So the
mesher's GC pressure comes from per-section objects (`SectionCompiler::compile` has 50 allocation sites) and fiber
switches, not per-vertex garbage.

### G-7 · Input events allocate an array each · *confirmed, minor*

`JSBody BrowserGlfw::installDomBridge`: `pushEvent([4,0,0,0,0,x,y])` etc. into `window.__gaiusGlfwEvents`. Mouse moves
are coalesced into one pending slot (`pushMouseMove`), which is good. Keys, clicks and `getCoalescedEvents()` points each
allocate an array. A preallocated `Int32Array` ring buffer would make input zero-garbage.

### G-8 · What makes each major GC slow: live heap size

These are covered in §6, but they matter here because a mark-compact pause scales with live data:
- the 86.4 MB asset pack `Uint8Array` held for the whole session (`HTML:L1511`);
- `teavm@initReflection` (#25417) materialising 64,792 reflection structs at startup;
- 32,767 `<clinit>`s' static graphs (`Blocks::<clinit>` alone has 1,029 `struct.new`);
- the unbounded sound-buffer cache (L-6);
- the 545-key telemetry object (R-8);
- large `window.__gaius*` registries (361 distinct `__gaius*` globals across the page and JSBodies).

Shrinking these makes every major GC shorter.

---

## 5. Chunk meshing, culling, lighting, and threads and workers

### C-1 · There are no client threads: every Java thread is a fiber on the page's main thread · *confirmed*

- `teavm.memoryRequirements` (`classes.wasm` custom section @152185984) = `{"min":539, "dataSize":33165797, "shared": false}`.
  There is **no shared memory**, so real threads are impossible.
- `#6959 java.lang.Thread::start` → `teavmDate.currentTimeMillis` + `EventQueue::offerWasmGC`, then
  `Thread$start$lambda::run` → `Fiber::start_0`.
- Consequence: vanilla's section-compile executor, the sound engine thread, Netty event loops, the voice-chat threads
  (`dev.gaius.fabric.compat.voicechat.BrowserVoiceThreads`) and IO pools all run **cooperatively on the UI thread, in the
  same time slice as rendering**. Any one of them that runs long (a big section compile, a JOrbis decode, a jzlib inflate)
  is a dropped frame.

### C-2 · Meshing gets 3–12 ms of every frame on the main thread · *confirmed*

**Where:** `JSBody dev.gaius.browser.BrowserRenderScheduler::adaptiveFrameWorkBudgetMillis`:

```js
config=root.__gaiusAdaptiveMeshing={ enabled:!(params&&params.get('adaptiveMeshing')==='0'),
  minMillis:number('meshMinMs',3,0.5,16), maxMillis:number('meshMaxMs',12,1,33) };
…
const millis=Math.max(config.minMillis,Math.min(config.maxMillis,refresh*(1 -budget.gameShare) -1.5));
```

The fixed fallbacks are in `classes.wasm #16848 effectiveFrameWorkBudgetNanos`: `i64.const 6000000` (fast profile) /
`i64.const 3000000`. Drain caps are in `#67957 shouldContinueDrain`: `i32.const 32` (fast) / `i32.const 8` tasks.

**Analysis.** At 60 Hz with a light scene (`gameShare≈0.2`): `16.67×0.8−1.5 ≈ 11.8 ms` of meshing. Add the game's own
render time and the frame overruns 16.7 ms whenever there is a backlog. That backlog exists exactly when moving, flying or
teleporting, which is when smoothness matters most. The budget is measured *between* tasks, so a single large section
compile (a 16³ section full of water, leaves and fences can take 5–20 ms in WASM on mid-range CPUs; inferred) blows
straight through it. The "adaptive" share is an exponential moving average over 1-second windows
(`gameShare*0.75+share*0.25`), which is too slow to react to a sudden spike.

**Fixes.**
1. *Wrapper-JS (URL params already exist):* default `meshMaxMs` to **4** and `meshMinMs` to **1.5**.
2. *Java-source:* make `SectionCompiler::compile` resumable. Yield every N blocks while over budget. Compile nearest-first
   and frustum-visible-first.
3. *Architecture:* see C-6 for moving meshing off the main thread.

### C-3 · Vanilla section renderer and vanilla occlusion · *confirmed*

See R-2. The visibility graph is vanilla `SectionOcclusionGraph` + frustum, and MoreCulling helps block-face culling.
Litematica adds its own `ChunkRenderDispatcherLitematica` (`#12652 uploadVertexBufferByBlockLayer`,
`ChunkRenderWorkerLitematica::processTask`), **a second meshing pipeline** whenever a schematic is loaded.

### C-4 · The local server compresses every packet over 256 bytes, and the client inflates it on the main thread · *confirmed*

**Where:** `server.js:187241`, the default `server.properties` the worker writes:
`"…max-tick-time=-1","motd=Gaius Integrated Server","network-compression-threshold=256",…`.
Client side: `dev.gaius.browser.BrowserCompressionDecoder` (`#197039 decode`, 7,948 B; `#242406 pump`, 6,311 B) on top of
**jzlib** (pure-Java zlib: `com.jcraft.jzlib.InfBlocks::inflate_flush`, …) compiled into the client WASM. The server
side uses jzlib's `Deflate` in the TeaVM-JS worker.

**Root cause.** Vanilla turns compression off for in-memory connections. Here the client↔worker link is a MessagePort
pretending to be a socket (`registerLocalPort`, `HTML:L1243–1342`), so compression stays on. Chunk packets (~10–60 KB
each) are deflated with pure-JS jzlib in the worker and **inflated with jzlib in WASM on the main thread**, purely to cross a
`postMessage` that already transfers buffers with zero copies
(`entry.localPort.postMessage(batch.buffer,[batch.buffer])`, `server.js:2528` and JSBody network code).

**Fix.** *Config, one line.* Write `network-compression-threshold=-1` into the integrated server's properties, or force
`Connection.setupCompression(-1)` for `gaius-local` sessions. This saves CPU on both threads and shortens chunk arrival
latency.

### C-5 · The bridge poller runs 100 times a second, forever · *confirmed*

`HTML:L1342`:
```js
setInterval(() => { installLocalBridgeHostPatch(); consumePortablePendingLocalPorts(); }, 10);
```
It is never stored and never cleared. After the bridge is patched (`bridge.__gaiusLocalHostPatch === true`), each tick still
does `Object.getOwnPropertyDescriptor`-style checks and a `Map.forEach`, waking the main thread 100 times a second in
competition with rAF and input. **Fix:** keep the handle and `clearInterval` it once `installLocalBridgeHostPatch()` returns
true *and* `portablePendingLocalPorts.size === 0`. Re-arm it from the `Worker.prototype.postMessage` hook (L1358) when a new
session starts.

### C-6 · Worker strategies, ranked by effort

`file://` pages cannot be cross-origin isolated, so `SharedArrayBuffer` and real WASM threads are out. What remains:
1. **Message-passing mesh worker (medium effort, big win).** Compile `SectionCompiler` and its dependencies into a separate
   small WASM-GC module run in a Worker. On each dirty section, `postMessage` a snapshot: palette ids and the light arrays of
   the section plus its neighbours, about 30–60 KB, *transferred*. The worker returns transferred vertex and index
   `ArrayBuffer`s. The main thread only uploads. This removes C-2 entirely.
2. **OffscreenCanvas client (large effort, biggest win for stability).**
   `canvas.transferControlToOffscreen()` → run the whole client WASM in a dedicated Worker with WebGL2 on the
   OffscreenCanvas. Forward input events through a transferred `MessagePort` ring. Page DOM work (14 `setInterval`s,
   overlays, the voice UI) can then never stall a frame, and the page's GC no longer pauses the game.
3. **Integrated server to WASM (G-1).** This is already in a worker; making it fast feeds chunks faster.

### C-7 · The hotpath helper WASM copies in and out of its own memory · *confirmed*

`decoded/wasm.bin` (2,072 B) exports `gaius_shift_indices`, `gaius_repack_interleaved` and `gaius_unpack_bit_storage`
with their own linear memory. `HTML:L1612–1727` instantiates it (`instantiateStreaming`, L1622) and copies inputs into
`*_input_ptr` regions and results back out (`gaius_unpack_bit_storage_input_ptr/output_ptr`, L1641–1644, L1710–1727). It is
used for palette bit-unpacking (chunk data) and index shifting (R-3). The compute is fast, but each call pays two `set()`
copies. Since the main module also has linear memory (`env.memory` import), pass the main module's memory to the hotpath
module as an import and operate in place.

### C-8 · Lighting and the light engine

The light engine (`net.minecraft.world.level.lighting.*`) runs inside the server worker under G-1's BigInt `long` regime.
`SectionPos`/`BlockPos` longs are the queue keys, so it is one of the parts slowed most by BigInt. On the client, light data
arrives inside chunk packets, so C-4 applies. Fixing G-1 and C-4 is the lighting fix.

---

## 6. Main-thread game loop, timers, ticks, input and audio

### 6.0 Frame anatomy

```
rAF(t) ─► JSBody scheduleFrameYield's rAF arrow: noteRaf(t); postTask()  ── MessageChannel.postMessage(id)
            │                                                            (R-7: frame leaves the rAF callback)
            ▼
       port1.onmessage → finish('message') → gaiusResumeWhenGpuReady()
            │  if 3 fences outstanding → setTimeout(poll,2) … ≤250 ms      (R-6)
            ▼
       resume()  ── Java fiber continues: Minecraft.runTick → client ticks (0..N at 20 Hz)
                    → BrowserRenderScheduler.beginFrame → meshing budget 3–12 ms (C-2)
                    → LevelRenderer / GUI → ~thousands of BrowserOpenGL calls (R-1)
                    → glfwSwapBuffers → JSBody swapBuffersJs (fps counters) → scheduleFrameYield(...) again
```

Alongside it, in the same thread: the FPS-HUD rAF loop (`HTML:L1891`), the shader-pack rAF hook when active (`HTML:L8690`),
14 `setInterval`s (below), DOM overlays, and every fiber (sound, network, IO) woken through `postMacrotask`
(`JSBody dev.gaius.browser.BrowserRuntimeJs::postMacrotask`, another MessageChannel).

### L-1 · About 157 timer wake-ups per second from the wrapper alone · *confirmed*

| Line | Period | Work | Ever stops? |
|---|---:|---|---|
| `HTML:L1342` | **10 ms** | bridge patch + pending-port scan (C-5) | **never** |
| `HTML:L5116` | 100 ms | menu-button visibility, DOM `hidden` writes | no |
| `HTML:L9462` | 100 ms | same pattern (extras panel) | no |
| `HTML:L9939` | 100 ms | voice-chat button visibility | no |
| `HTML:L10028` | 100 ms | menu-music volume (`readVolumes()` parses `options.txt` at most once per second, `HTML:L9976`) | no |
| `HTML:L10105` | 200 ms | title-screen check | no |
| `HTML:L10162` | 300 ms | title-screen watcher | self-clears |
| `HTML:L1951` | 500 ms | perf HUD text (early-returns if hidden) | no |
| `HTML:L9759` | 500 ms | attribute-swap / mace-aura HUD | no |
| `HTML:L10265` | 500 ms | recorder tick (only while recording) | yes |
| `HTML:L1974` | 1 s | status box | no |
| `HTML:L10345` | 1 s | world-select worker pre-warm | no |
| `HTML:L4462` | 3 s | `localStorage.setItem` runtime lease (**synchronous storage I/O**) | on release |
| `HTML:L158` | 5 s | storage guard keep-alive | no |

Each wake-up is a task that can land just before a rAF and push the frame back. The 10 ms one alone is 100 tasks per second.
The 100 ms DOM pollers repeatedly assign `button.hidden = true` and similar, which invalidates style when the value
actually toggles and costs a task either way.

**Fix.** *Wrapper-JS.*
1. Clear L1342 after success (C-5).
2. Replace the four 100 ms pollers with **one** 250 ms poller that compares a cheap screen-state key
   (`__gaiusMinecraftState.screen + '|' + !!level`) and touches the DOM only on change. Better still, have the Java side
   dispatch a `gaius-screen` `CustomEvent` when the screen changes.
3. Replace the `localStorage` lease heartbeat with `navigator.locks.request('gaius.runtime', …)` (Web Locks), which has no
   polling and no synchronous I/O. Fall back to `BroadcastChannel` where locks are unavailable.

### L-2 · Hidden tabs keep rendering at about 10 fps · *confirmed*

`JSBody scheduleFrameYield`: `if(hidden){ setTimeout(()=>finish('timer'),100); }`. When the tab is hidden the client still
renders full frames at about 10 Hz (browsers further throttle timers to 1 Hz after a few minutes). That burns CPU and GPU,
and the fence queue and buffers stay full. **Fix:** when hidden, skip rendering entirely and run only the 20 Hz tick needed to
keep the network alive. Re-sync on `visibilitychange`.

### L-3 · Client ticks and catch-up

Client ticks (`classes.wasm #69742 Minecraft::tick`, 8,806 B, called from `#69193 Minecraft::runTick`, 12,117 B) run inside the frame fiber. After a long frame,
vanilla's `DeltaTracker` runs up to 10 ticks back-to-back. With meshing and GC spikes, that turns one 100 ms hitch into a
200 ms one, a spiral. `Minecraft::tick`'s reachable call graph contains 3,179 static allocation sites, including
`ChatHeads::detectPlayerAndAddChatHead`, `KillBuddies::tick` (PvP Optimizer) and `BrowserFilePersistence::writeVirtualFile`.
**Fix:** *Java-source.* Cap catch-up at 2–3 ticks in the browser build. Audit `writeVirtualFile` (file persistence) so it
never runs synchronously inside a tick. Move it to `requestIdleCallback`.

### L-4 · Server tick loop in the worker

The worker runs `MinecraftServer` with TeaVM's coroutine transform. Every tick-loop `waitUntilNextTick`/`managedBlock`
suspends and resumes through `$p` state machines, with all `long` timing arithmetic as BigInt (G-1). Slow-probe telemetry
(`globalThis.__gaiusSlowProbeTelemetryEnabled`, `server.js:288–293`) is gated, which is fine. `max-tick-time=-1` is already set (`server.js:187241`), so the
server watchdog is not a factor. **Fix:** G-1.

### L-5 · Input latency · *confirmed*

`JSBody BrowserGlfw::installDomBridge` (17,872 chars) registers `keydown`×3, `keyup`, `mousedown`, `mouseup`×2,
`mousemove`, `pointermove` (uses `getCoalescedEvents()` when not locked), `wheel`, `pointerlockchange`, `blur`, `focus`,
`resize`, `paste`, `contextmenu`, `auxclick`, `touchend`, `fullscreenchange`, `pagehide`, `beforeunload`. Events are queued
in `window.__gaiusGlfwEvents`, and Java drains them once per frame. Mouse moves under pointer lock are coalesced
(`pushMouseMove` overwrites the pending slot). That is the right design.

Issues:
- **One frame of added latency** from R-7: input is drained when the MessageChannel task runs, after rAF.
- `c.requestPointerLock()` is called without options. Pass `{unadjustedMovement: true}` for raw, unaccelerated mouse
  input where supported, falling back on rejection.
- The extras script adds **capture-phase** `keydown` listeners on `window` (`HTML:L9742`, `L9746`, `L10027`). These run
  before the game's handler on every keypress. Keep them cheap (they are), but scope them to when their UI is open.

### L-6 · Sounds are decoded with pure-Java JOrbis on the main thread, on first play, and cached without bound · *confirmed (cache growth is an estimate)*

**Where:** `classes.wasm #68604 net.minecraft.client.sounds.SoundBufferLibrary::lambda$getCompleteBuffer$0` calls
`ResourceProvider::open` → `JOrbisAudioStream::<init>` → `FloatSampleSource::readAll` → `SoundBuffer::<init>`. The decode
is **JOrbis** (`com.jcraft.jorbis.DspState::synthesis_blockin`, …) compiled to WASM, running on the main-thread fiber
scheduler. The asset pack's `assets/minecraft/sounds.json` marks **0** entries `preload` and **0** `stream`, so every
sound is decoded the first time it plays, which is a hitch exactly when something happens (explosion, mob, block break).
The PCM is then handed to `JSBody BrowserOpenAL::bufferDataJs`, which converts it *again* per sample:

```js
audio=ctx.createBuffer(channels,frameCount,frequency);
… out[frame]=Math.max(-1,Math.min(1,view.getInt16(offset,true)/32768));   // DataView per sample
```

So each sound exists twice, as Java PCM and as a JS `AudioBuffer`. A native path exists
(`JSBody dev.gaius.browser.BrowserSoundDecoder::decodeJs`, which uses `ctx.decodeAudioData(ogg.slice().buffer)`). It
round-trips too: Float32 → interleaved `Int16Array` → Java → back to Float32.

**Scale.** The pack holds **4,097 OGGs, 5,340 s (1.5 h)** of audio: 4,056 mono and 41 stereo; 3,460 at 48 kHz and 636 at
44.1 kHz. Decoded to Float32 that is **≈1.07 GB**. Vanilla's `SoundBufferLibrary` keeps every buffer until a resource
reload, so a long session's memory grows with every distinct sound heard, possibly twice over (Java + JS).

**Fix.** *Java-source + JSBody.*
1. Decode with `decodeAudioData` (native, off-main-thread in browsers) and keep the `AudioBuffer` **only in JS**, keyed by
   the resource path. Java holds an int handle.
2. Never copy PCM into Java.
3. Keep an LRU capped at about 64 MB of PCM.
4. Pre-decode the 30–50 most common sounds (steps, dig, hit, UI click) during the loading screen.

### L-7 · Voice-chat mic capture uses the deprecated main-thread `ScriptProcessorNode` · *confirmed*

`JSBody dev.gaius.fabric.compat.voicechat.BrowserVoiceAudio::micOpen`: `ctx.createScriptProcessor(1024,1,1)` with an
`onaudioprocess` callback that resamples into a ring buffer. `ScriptProcessorNode` callbacks run **on the main thread**
about every 21 ms (1024 frames at 48 kHz). With meshing taking up to 12 ms of the frame (C-2), they get delayed and
the mic drops out. The Opus encoder (`de.maxhenkel.voicechat.concentus`, 511 KB of code) also runs in WASM on the main thread.
**Fix:** move capture and resampling to an `AudioWorkletProcessor`. Post 20 ms frames to the main thread or, better, to a
Worker running the Opus encoder.

### L-8 · AudioContext settings

Every context uses `latencyHint:'interactive'` (9 occurrences in JSBodies), which is right for game SFX. Menu music uses
an `<audio>` element (`HTML:L9956`) driven by the 100 ms volume poller (L10028). That is fine, but fold it into the single
poller from L-1.

---

## 7. Startup and runtime memory bloat from the embedded payloads

### M-1 · Boot memory timeline (model)

Numbers come from exact byte and character counts. The base122 and gunzip timings are from Node 22 (same V8) running the
page's own decoder offline, `tools/decode122.mjs`. Browser-internal overheads (parser buffers, blob storage, the
compiled-code cache) are estimates, marked ≈.

| # | Phase (code) | New allocations | Live at end of phase (cumulative, ≈) |
|---|---|---|---|
| 1 | HTML download/read + parse (130,119,141 B) | resource buffer ≈130 MB (transient) | ≈130 MB |
| 2 | Parser creates the payload `<script>` Text nodes. Chars reach U+027F, so **16-bit strings** | classes 88.0 + server 37.5 + vanilla 121.2 = **246.7 MB** | ≈377 MB |
| 3 | `payloadBlob()` ×3 starts synchronously at script eval: vanilla `L1344`, server `L1350`, classes/wasm/wasmrt `L1410–1417`. `element.textContent` (`L1204`) + `element.remove()` + `text.split("\n")` (`L1207`). The strings stay pinned by each decoder's `chunks` array until it finishes | substrings (sliced, ≈0) | ≈377 MB, minus parser buffer once released |
| 4 | `compressedBlob122` (`L1146–1178`): **`new Uint8Array(text.length * 2)` per 1 M-char chunk** (`L1151`). It holds 0.875 B/char of output, but `out.subarray(0,o)` (`L1170`) keeps the whole 2 B/char buffer alive until `new Blob(parts)`. The three decoders interleave via `setTimeout(0)` every 4 chunks (`L1171`) | scratch **246.7 MB** (2.22× the 111.2 MB actually decoded) | **≈620 MB peak** (strings + scratch), before the blobs |
| 5 | `new Blob(parts, {type:"application/gzip"})` ×3 | blob storage 39.7 + 16.9 + 54.7 = 111.2 MB | strings and scratch become collectable |
| 6 | `decompress("classes")` (`L1214–1227`): `DecompressionStream` → `Response.blob()` → `new Blob([decompressed])` | **152.2 MB** wasm Blob (`__gaiusClassesUrl`, `L1415`, **never revoked**) | |
| 7 | `runtime.load(classesUrl)` → `fetch` → `WebAssembly.compileStreaming(response,{builtins:["js-string"]})` (`wasmrt.bin` L932/L1052) | module wire bytes ≈152 MB kept by V8, plus Liftoff/TurboFan code for 60.8 MB of bytecode (≈1–2× code size) | |
| 8 | Instantiate: linear memory `min 539 pages` = 35.3 MB, of which **33.2 MB `dataSize`** is copied from the data section. `teavm@initializer` (#276178, **4.71 MB, 1.2 M instructions, a single function**) and `teavm@initReflection` (#25417, 808 KB, 64,792 `struct.new`) run | ≈35 MB linear + reflection and static heaps | |
| 9 | Vanilla assets (`L1474–1511`): `source.arrayBuffer()` (54.7 MB copy, `L1477`) → `new Blob([bytes])` (another copy, `L1464`) → `DecompressionStream` → `new Uint8Array(await new Response(stream).arrayBuffer())` | **86.4 MB** kept for the session as `window.__gaiusVanillaAssets.bytes` (`L1511`), plus a transient ≈2× during `Response.arrayBuffer` concatenation | |
| 10 | Splash (`HTML:L5163–5165`): 4 WebP strips, each **1000×4280** → 17.1 MB RGBA each, **68.5 MB** decoded; plus the 1120×180 studios image and an OGG | ≈70 MB transient, overlapping phases 4–8 | |
| 11 | Singleplayer start: the `Worker.prototype.postMessage` hook (`L1355–1409`) does `blob.arrayBuffer()` of the 16.9 MB server gzip, **fresh per start**, and transfers it. The worker gunzips → 91 MB JS → `import`/`importScripts` | worker: 16.9 + 91 MB source + V8 parse and bytecode | |

**Takeaway.** The transient peak during phases 2–8 is in the **0.7–1.0 GB** range for a page that a mid-range Chromebook
renderer process can barely hold (inferred). That is the "unstable" part: tab crashes ("Aw, Snap!"/OOM) during boot or at
world load on 4 GB devices, and long GC pauses afterwards because 300+ MB stays live.

### M-2 · base122 decode CPU on the main thread · *measured offline*

Node 22: classes 428 ms, vanilla 484 ms, server 140 ms → **≈1.05 s** of tight JS loops on a desktop CPU. In the page this
runs on the main thread in slices of 4 chunks (about 4 M chars, roughly 40 ms per slice on desktop and 120–200 ms on low-end
ARM, inferred), so the boot splash animation stutters. Gunzip adds 0.5 + 0.3 + 0.24 s through `DecompressionStream`.

**Fixes (wrapper-JS).**
1. **Decode into one exact-size buffer.** `data-gaius-size` is already in the markup (`39672558`, …), so allocate
   `new Uint8Array(size)` once and write each chunk at its running offset. Peak scratch drops from 246.7 MB to 111 MB, and no
   `Blob(parts)` concatenation is needed.
2. **Stream instead of buffering.** Feed each decoded chunk straight into a `DecompressionStream`'s writer
   (`ds.writable.getWriter().write(chunkBytes)`) and pipe its readable into `WebAssembly.compileStreaming(new Response(ds.readable,
   {headers:{'content-type':'application/wasm'}}))`. Compilation then overlaps decoding, and neither the 39.7 MB gzip Blob nor the
   152 MB wasm Blob ever exists.
3. **Decode sequentially, classes first.** Do not start vanilla and server at script-eval time (`L1344`, `L1350`). Kick them
   off after the module is compiling. Start server **only when singleplayer starts**.
4. **Run base122 in a Worker.** Post the chunk strings, which are copied but are 1-byte-per-char-safe, and transfer back the
   bytes. This keeps the splash smooth and the main thread free.
5. Drop each chunk string reference as it is consumed (`chunks[i] = null`), so the 246.7 MB of text is freed progressively.

### M-3 · The 50.7 MB WASM `name` section · *measured*

`sections.txt`: custom `name` @101445528, 50,740,451 bytes, which is **33.3%** of the module. It is needed only for
human-readable stack traces. Stripping it (`wasm-opt --strip-debug`, or TeaVM `debugInformation=false` /
`obfuscated=true`) measured offline:

| | raw | gzip -6 |
|---|---:|---:|
| current | 152,186,164 | 38,780,895 |
| without `name` | 101,445,708 | 30,940,062 |
| **saving** | **−50.7 MB (−33%)** | **−7.84 MB (−20%)** → ≈ −9.0 M base122 chars → **−17.9 MB of DOM UTF-16** and ≈ −9 MB of HTML |

V8 keeps the module's wire bytes for lazy compilation, so this is also **≈50 MB less resident memory for the whole
session**. TeaVM's `exceptionFrameRegex` (`wasmrt.bin` L3) resolves frames by code offset, so stack traces can be
symbolicated offline against an unstripped build.

### M-4 · Other module weight

- `teavm@initializer` is one **4.71 MB function** (1,199,631 instructions). Liftoff must compile it in one piece, and V8's
  optimiser handles functions this size poorly. Ask TeaVM to split class initialisation into per-class functions, which it
  already does for `<clinit>` (32,767 functions, 6.72 MB), and initialise lazily.
- 1.09 MB of interface-check functions (`@isSupertypes`, 14,172 functions). These are binary searches and fine at runtime (§1.3).
- Code reachable but unused on the client: datafixers 2.54 MB, `server.commands` 1.27 MB, `data.worldgen` 1.12 MB,
  Realms 0.81 MB, ICU 0.61 MB, gametest 0.14 MB, jsonrpc 0.16 MB. With TeaVM's whole-program reachability, keep these from
  the client entry points (Realms UI and datafixer bootstrap are the usual culprits), or `@JSExport`-gate them behind
  lazy loading.
- The data section is **33.2 MB**, all copied into linear memory at instantiation (`dataSize` in `teavm.memoryRequirements`),
  so those bytes are resident twice.

### M-5 · Object URLs and Blobs pinned for the whole session · *confirmed*

`URL.revokeObjectURL` is called only for `script.temporaryUrl` (worker), the recorder and two download links. **Never** for
`__gaiusClassesUrl` (152 MB Blob), `__gaiusWasmRuntimeUrl`, `__gaiusHotpathWasmUrl`, `__gaiusSingleplayerWorkerUrl` or
`__gaiusSingleplayerServerGzipUrl` (16.9 MB, `L1415–1425`). An unrevoked blob URL keeps its Blob alive.
**Fix:** revoke `__gaiusClassesUrl` right after `runtime.load()` resolves (`HTML:L4747–4749`). Keep the server gzip as a Blob
only if singleplayer can restart; otherwise revoke after the first start.

### M-6 · The asset pack: 86.4 MB resident, plus content bloat · *measured*

- `window.__gaiusVanillaAssets = {bytes, index, …}` (`HTML:L1511`) keeps the whole decompressed pack, plus a
  23,345-key index object parsed from a 1.68 MB JSON, alive for the session. Assets are then copied again into Java
  `byte[]` on read.
  **Fix:** keep the pack *compressed per entry* (store each file individually deflated, or as sorted ranges in an
  OPFS/IndexedDB blob) and inflate on demand. Or keep the decompressed pack in OPFS and `getFile().slice(o, o+l)` per read,
  so it lives on disk, not in RAM.
- Content:

| Item | Size | Note |
|---|---:|---|
| 4,097 OGG sounds | 57.1 MB | 66% of the pack. Lazy-load per sound from storage (L-6) |
| non-`en_us` language files (346 lang files total) | **5.14 MB** | load only the selected locale |
| duplicate entries (byte-identical) | 847 KB in 1,078 entries | e.g. 45 identical Fabric module icons (1,555 B), Sodium-Extra `es_*`, `de_*`, `pt_*`, `fr_*`, `zh_*` locale copies |
| title panorama `panorama_0…5.png` | 2.74 MB (6×1024² → 25 MB RGBA) | use 512² or JPEG/WebP |
| `pvpoptimizer/textures/vfx/soft_poof.png` | 705 KB (1280² → 6.5 MB RGBA) | downscale |
| unifont `.zip` ×3 | 1.89 MB | load only when a non-Latin glyph is first needed |
| `data/minecraft/structure` `.nbt` | 3.69 MB | server-only; ship only in the server's pack |
| datapack JSON (`worldgen`, `loot_table`, `advancement`, `recipe`, tags) | ≈5.0 MB | server-only on a client that does not host |

### M-7 · Splash art kept as JS string literals · *confirmed*

`HTML:L5163–5165` keeps 2.37 MB of base64 inside a `<script>`. V8 retains script source for lazy compilation and
`Function.prototype.toString`, so those 2.37 MB live as long as the page. Decoding the four 1000×4280 strips costs **68.5 MB** of
bitmap at the worst possible moment (phases 4–8). **Fix:** put the frames in a `<link rel=preload>`-free `<img>` with
`decoding="async"`, or better, one 1000×1070 sprite sheet. Call `img.decode()`, then drop the references and `close()` any
ImageBitmaps after the animation (`amjGo`, `HTML:L5235–5267`).

### M-8 · No second-boot cache

Every launch repeats all of the above: about 2–3 s of CPU, 0.7–1 GB transient and WASM compilation from scratch. Code caching
for WASM works only for HTTP(S) responses (V8 caches `compileStreaming` results keyed by URL and response), not for `blob:`
URLs. **Fix options:**
(a) Serve the same files over HTTPS (GitHub Pages works), split into `classes.wasm`, `server.js.gz` and `assets.pack`, with long
`Cache-Control`. The browser then caches compiled code and skips base122 entirely.
(b) For `file://`, after the first decode, store the gzip bytes in IndexedDB/OPFS keyed by the payload sha256. On later boots,
read from storage and **never call `textContent`** on the payload elements, but remove them immediately. That skips phases
3–5 (≈500 MB transient and ≈1 s of CPU). The HTML parser still builds the 247 MB of Text nodes, and wrapping them in
`<template>` would not prevent that. To avoid it as well, move the payload `<script>` elements to the **end** of the file,
after all code, and on a cache hit call `window.stop()` before the parser reaches them. *(Untested idea: verify it in each
target browser.)*

---

## 8. Ranked fix plan

Effort: **S** = hours, **M** = days, **L** = weeks. Type: **W** = wrapper JS (plain JS in the HTML, editable today),
**B** = build or config (rebuild TeaVM output, repack payloads), **J** = Java source change + rebuild.
Gains are engineering estimates unless marked measured.

| Rank | ID | Fix | Type | Effort | Expected gain |
|---:|---|---|:-:|:-:|---|
| 1 | C-2 | Cap meshing at 4 ms per frame (pre-seed `__gaiusAdaptiveMeshing`, or `?meshMaxMs=4`) | W | S | removes the 8–12 ms meshing spikes while moving |
| 1b | R-4 | Lower the default shadow cap from 1024/256 MB to e.g. 128/32 MB (`HTML:L1564–1572`, or `?totalShadowMB=128&singleShadowMB=32`) | W | S | bounds a potential 1 GB of CPU copies (check rendering) |
| 2 | R-11 | Auto render-scale down to 0.5 through `__gaiusUserRenderScale` (the DPR floor is clamped to 1.0); derive `targetFps` from refresh | W | S | large FPS gain on fill-rate-bound GPUs |
| 3 | R-6 | Disable or relax the GPU fence pacer (pre-seed `__gaiusGpuPacer`) | W | S | even frame pacing; no 4 ms quantised waits |
| 4 | C-5, L-1 | Clear the 10 ms bridge poller; merge 100 ms UI pollers; Web Locks lease | W | S | −100+ wake-ups/s; no sync localStorage writes |
| 5 | M-2 | Exact-size single-buffer base122 decode; drop chunk strings as consumed | W | S | −135 MB peak (measured: scratch 246.7 → 111.2 MB) |
| 6 | M-2 | Decode sequentially; defer the server payload to singleplayer start | W | S | −100–200 MB peak; faster time-to-menu |
| 7 | M-5 | Revoke `__gaiusClassesUrl` after load; revoke the others when done | W | S | −152 MB pinned Blob |
| 8 | G-4 | FPS HUD: native `Float32Array.sort()` / histogram instead of `Array.from(...).sort(cmp)` | W | S | removes a 1–2 ms once-per-second hitch |
| 9 | L-5 | `requestPointerLock({unadjustedMovement:true})` | W | S | raw mouse input |
| 10 | M-3 | Strip the WASM `name` section | B | S | **measured:** −50.7 MB raw / −7.84 MB gzip; ≈ −50 MB resident |
| 11 | C-4 | `network-compression-threshold=-1` for the integrated server | B | S | no jzlib deflate/inflate per chunk packet |
| 12 | R-1 | TeaVM: emit no code for primitive `wrap*`/`unwrap*` | B | S–M | −61% of GL-bridge crossings; ≈0.2–2 ms per frame |
| 13 | M-6 | Trim the asset pack: locales on demand, dedupe, server-only data out of client, smaller panorama | B | S–M | **measured:** −5.14 MB locales, −0.85 MB duplicates, ≈ −8.7 MB server-only data |
| 14 | R-9 | Shader-pack wrappers: fixed-arity paths, no per-draw closures | W | M | 6k–15k fewer allocations per frame with a pack on |
| 15 | R-8 | Gate all GL telemetry behind one init-time constant | B/W | M | lower per-call overhead; smaller live heap |
| 16 | M-8 | HTTPS hosting with split files (code caching), or an OPFS/IDB cache on `file://` | B/W | M | second boot: no base122, no recompilation |
| 17 | G-1 | Integrated server → TeaVM **WasmGC** (native `i64`, no BigInt) | B/J | M–L | multi-× server tick throughput (inferred); faster chunks and light |
| 18 | L-6 | Native `decodeAudioData`, AudioBuffers JS-side only, LRU cap, pre-decode common sounds | J | M | no first-play hitches; bounded memory |
| 19 | R-7 | Resume the frame fiber inside the rAF callback | J | M | −1 frame of latency; steadier vsync |
| 20 | R-3 | Bake base-vertex into indices at upload; LRU (not clear-all) for the shifted-index cache | J/W | M | no CPU index rewriting or per-draw string keys |
| 21 | R-4, R-5 | Avoid cross-kind copies and misaligned formats; `texStorage2D` + `texSubImage2D` for texture buffers | J/W | M | no `getBufferSubData` stalls; shadows not needed (default cap 1 GB) |
| 22 | L-7 | AudioWorklet mic capture; Opus in a worker | J | M | no voice dropouts under load |
| 23 | L-3 | Cap client tick catch-up at 2–3; move file persistence to idle time | J | S | no hitch spirals |
| 24 | M-4 | Split `teavm@initializer` (4.71 MB function); keep datafixers, Realms and gametest out of the client | B | M | faster compile and start; −5+ MB code |
| 25 | R-1 | GL **command buffer** (one JS flush per pass) | J | L | ≈30k crossings per frame → dozens |
| 26 | C-6 | Message-passing mesh worker, or OffscreenCanvas client in a worker | J | L | main thread free for frame and input; biggest stability gain |
| 27 | R-2 | Port Sodium's renderer to `BrowserOpenGL` (or relabel the menu) | J | L | Sodium-class chunk rendering |

### 8.1 Drop-in wrapper patches

These are edits to plain-JS blocks in `Unstable Client.html`. They were not applied, because this audit is read-only.

**Patch A: runtime smoothness (put before the launcher, e.g. at the top of the `HTML:L1430` script).** Each object below is
read by a JSBody only when it is *absent* (`let config=root.__gaiusAdaptiveMeshing; if(!config){…}`,
`let gaiusGpuPacer=root.__gaiusGpuPacer; if(!gaiusGpuPacer){…}`), so pre-seeding overrides the defaults without a rebuild:
```js
// C-2: meshing budget 1.5–4 ms instead of 3–12 ms
window.__gaiusAdaptiveMeshing = { enabled: true, minMillis: 1.5, maxMillis: 4 };
// R-6: no fence pacer (the compositor already applies backpressure); keep ?gpuPacing=1 to re-enable for testing
if (new URLSearchParams(location.search).get("gpuPacing") !== "1")
  window.__gaiusGpuPacer = { fences: [], enabled: false, waits: 0, waitedMillis: 0, longestWaitMillis: 0 };
```
R-11: the resolver clamps the DPR floor to 1.0, so drive the user render scale (honoured in [0.25, 1)) from the existing
auto-degrader. Insert this into `maybeDegradeResolutionForFps()` (`HTML:L1820`) right after the line
`const minDpr = inWorld ? … : …;` and **before** the existing `if (fps.lowSamples < 3 || window.__gaiusMaxDpr <= minDpr) return;`:
```js
// Only auto-scale when the player has not picked a render scale in the settings screen.
if (window.__gaiusAutoRenderScale === undefined) window.__gaiusAutoRenderScale = !(Number(window.__gaiusUserRenderScale) > 0);
const scale = Number(window.__gaiusUserRenderScale) || 1;
fps.scaleUpSamples = fps.scaleUpSamples | 0;
if (!window.__gaiusAutoRenderScale) { /* respect the user's choice */ }
else if (window.__gaiusMaxDpr <= minDpr && fps.lowSamples >= 3 && scale > 0.5) {
  window.__gaiusUserRenderScale = Math.max(0.5, scale - 0.125);              // 1 → 0.875 → … → 0.5
  fps.lowSamples = 0; fps.lastDprChangeAt = nowMs;
  window.__gaiusApplyCanvasResolution && window.__gaiusApplyCanvasResolution(innerWidth, innerHeight, true);
} else if (measured >= recoveredTarget && scale < 1 && ++fps.scaleUpSamples >= 5) {
  window.__gaiusUserRenderScale = Math.min(1, scale + 0.125) >= 1 ? 0 : scale + 0.125;   // 0 = "unset" → 1×
  fps.scaleUpSamples = 0; fps.lastDprChangeAt = nowMs;
  window.__gaiusApplyCanvasResolution && window.__gaiusApplyCanvasResolution(innerWidth, innerHeight, true);
}
```
Also make the target follow the display. `targetFps` at `HTML:L1543` is computed at boot, before the frame driver has
measured the refresh rate (`__gaiusFrameBudget.refreshMillis` is created later by `scheduleFrameYield`). So compute it at the
top of `maybeDegradeResolutionForFps()` and use it in place of `targetFps` in the `lowTarget`/`recoveredTarget` lines:
```js
const refreshMs = window.__gaiusFrameBudget && window.__gaiusFrameBudget.refreshMillis;
const displayTargetFps = Number(urlParams.get("targetFps")) ||
  (refreshMs > 0 ? Math.max(30, Math.min(260, Math.round(1000 / refreshMs))) : 60);
```

**Patch B: stop the 100 Hz poller (`HTML:L1342`).**
```js
const bridgePoll = setInterval(() => {
  const ok = installLocalBridgeHostPatch();
  consumePortablePendingLocalPorts();
  if (ok && portablePendingLocalPorts.size === 0) clearInterval(bridgePoll);
}, 10);
// and inside the Worker.prototype.postMessage hook (L1358), when a new "start" arrives, re-arm the same poll.
```

**Patch C: exact-size decode (`HTML:L1146–1178`).** Same algorithm, one output buffer, chunk strings released as they are consumed:
```js
async function compressedBlob122(chunks, size) {
  const illegal = [0, 10, 13, 60];
  let out = new Uint8Array(size > 0 ? size : chunks.reduce((n, c) => n + c.length, 0) * 2);
  let o = 0;
  for (let index = 0; index < chunks.length; index++) {
    const text = chunks[index]; chunks[index] = null;            // free the UTF-16 text progressively
    let acc = 0, bits = 0;
    for (let i = 0; i < text.length; i++) {
      const c = text.charCodeAt(i);
      if (c < 128) { acc = (acc << 7) | c; bits += 7; }
      else { const v = c - 128; acc = (acc << 7) | illegal[v >> 7]; bits += 7;
             if (bits >= 8) { bits -= 8; out[o++] = (acc >> bits) & 255; acc &= (1 << bits) - 1; }
             acc = (acc << 7) | (v & 127); bits += 7; }
      if (bits >= 8) { bits -= 8; out[o++] = (acc >> bits) & 255; acc &= (1 << bits) - 1; }
    }
    if ((index & 1) === 1) await new Promise((resolve) => setTimeout(resolve, 0));
  }
  return new Blob([o === out.length ? out : out.subarray(0, Math.min(o, size || o))], {type: "application/gzip"});
}
```
Then in `payloadBlob()` (L1199) pass `element.dataset.gaiusSize`, as it already does. Delete the `payloadBlob("server")` call at
`L1350` and create the server promise lazily inside the `Worker.prototype.postMessage` hook (L1358) on the first `"start"`.

**Patch D: unpin the wasm Blob (`HTML:L4747–4749`).**
```js
const teavm = await runtime.load(classesUrl);
if (String(classesUrl).startsWith("blob:")) { URL.revokeObjectURL(classesUrl); window.__gaiusClassesUrl = null; }
```

**Patch E: FPS HUD percentile (`HTML:L1932`).**
```js
const ordered = samples.slice(0, sampleCount).sort();            // Float32Array: native numeric sort, no comparator
```

**Patch F: raw mouse (anywhere before game start).**
```js
const rpl = Element.prototype.requestPointerLock;
Element.prototype.requestPointerLock = function (options) {
  let p; try { p = rpl.call(this, options || { unadjustedMovement: true }); } catch (e) { return rpl.call(this); }
  return p && p.catch ? p.catch(() => rpl.call(this)) : p;
};
```

**Patch G: lease without polling (`HTML:L4440–4466`).**
```js
if (navigator.locks) {
  navigator.locks.request("gaius.runtimeLease.v1", { ifAvailable: true }, lock => lock
    ? new Promise(release => { window.__gaiusReleaseRuntimeLease = release; })   // held until release()
    : (/* another tab owns it */ null));
} // else keep the existing localStorage heartbeat as fallback
```

### 8.2 Expected combined effect (estimates)

- **Frame-time spikes while moving:** most come from C-2, R-6 and L-1. Patch A + B should cut p99 frame time by roughly
  30–60% on mid-range hardware. On GPU-bound devices, the R-11 render scale adds a further 1.5–2× in fill-heavy scenes.
- **Boot peak memory:** M-2 + M-5 + M-3 ≈ −300 to −450 MB (decode scratch −135 MB measured, Blob −152 MB, name section
  −50 MB, concurrency −100+ MB). That moves 4 GB devices from "crashes" to "boots".
- **Steady-state memory:** M-5 + M-3 + M-6 + L-6 ≈ −250 MB, and the sound cache stops growing.
- **Server TPS and chunk speed:** G-1 + C-4 (inferred to be the largest server-side gains).

---

## 9. Appendix

### 9.1 Non-findings (checked, and they are fine)

- **Interface casts.** `java.util.function.Function@isSupertypes` (#1743, 137 KB) is a balanced binary search over
  class-tag ranges, about 13 compares per cast, not a linear scan.
- **`getError`.** `JSBody BrowserOpenGL::getError` returns `0` unless `?glErrors=1`, so it causes no per-call GPU sync by default.
- **The L2800–3997 GL diagnostic monkey-patches** are gated by `?diag=…` (`HTML:L2795`). They are off by default.
- **The L5410–9469 shader-pack wrappers** are gated at `HTML:L7231` and are only active with a stored or wanted pack.
- **Context attributes** (`alpha:false, antialias:false, powerPreference:'high-performance', preserveDrawingBuffer:false`)
  are sensible.
- **Per-vertex emission** (`BufferBuilder::addVertex`) is allocation-free.
- **Mouse-move coalescing** under pointer lock is already done.
- **Client→server packet batches** are transferred (`postMessage(batch.buffer,[batch.buffer])`), not cloned.
- **The main module uses `WebAssembly.compileStreaming(…, {builtins:["js-string"]})`** (`wasmrt.bin` L932). That is the right API.
  The only problem is that it compiles from a `blob:` URL, which gets no code caching (M-8).
- **Server code in the client module** (4.16 MB of `net.minecraft.server.*` + levelgen) is *not* a second server. Only 6
  `MinecraftServer` methods exist and there is no tick loop. It is a size issue only (M-4).

### 9.2 Reproducing the analysis

All tooling is self-contained (Python 3 + Node 22, no third-party packages) and reads a copy of the LFS object:

```bash
git lfs fetch origin <branch>          # downloads the object into .git/lfs without touching the working tree
cp .git/lfs/objects/14/9f/149f5f84… /tmp/work/unstable_client.html
python3 -I tools/map_structure.py /tmp/work/unstable_client.html out/          # tags, data-URIs, line index
node tools/decode122.mjs /tmp/work/unstable_client.html out/structure.json decoded/   # base122 → gzip → raw
python3 -I tools/wasm_index.py decoded/classes.bin index/classes                 # sections, imports, names
python3 -I tools/wasmdis.py meta  decoded/classes.bin index/classes/meta.pkl
python3 -I tools/wasmdis.py stats decoded/classes.bin index/classes/meta.pkl funcstats.tsv callgraph.tsv
python3 -I tools/wasmdis.py dis   decoded/classes.bin index/classes/meta.pkl 'BrowserOpenGL::bindBuffer$'
```

The tools themselves are not committed with this report. They lived in a scratch directory and are described here so the
numbers can be re-derived.

### 9.3 Glossary of the TeaVM idioms seen in the disassembly

| Instruction pattern | Meaning |
|---|---|
| `global.get X@initializer` + `call_ref t1` | class-initialisation check before a static access |
| `struct.new_default T` + `struct.set T.vt` | `new T()` (vtable set separately) |
| `call Array<…>@new` | Java array allocation |
| `global.get teavm@string<N>…` | interned string literal |
| `call teavmJso.wrapInt` / `unwrapInt` | primitive boundary crossing (identity at runtime, R-1) |
| `call teavmJso.callFunctionN` | call a JS function created from an `@JSBody` string |
| `br_on_non_null 0` … `WasmGCSupport::npe` | Java null check |
| `org.teavm.runtime.Fiber` / `EventQueue` | green threads (C-1) |
