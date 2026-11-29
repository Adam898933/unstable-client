# Make Unstable Client less laggy and more stable

A practical checklist. **Part 1 and Part 2 are for players** and need no file changes. **Part 3 is for whoever maintains
`Unstable Client.html`**: small JavaScript edits, with line numbers. **Part 4 is for whoever builds the game itself**, since
it needs recompiling. The evidence behind every item is in [`PERFORMANCE_AUDIT.md`](PERFORMANCE_AUDIT.md) and
[`CHROMEBOOK_AND_SODIUM.md`](CHROMEBOOK_AND_SODIUM.md). The IDs in brackets, like *(C-2)*, point to the matching finding there.

> **Why it lags:** the whole game runs on one browser thread, and that thread also builds chunks, decodes sounds and runs page
> timers. **Why it crashes:** loading the 130 MB file temporarily needs about 0.7–1.0 GB of memory, which is too much for many
> 4 GB laptops.

---

## Part 1: Do this now (players, about 5 minutes)

### ☐ 1. Launch with the tuning URL

Open the file, click the address bar, and add this to the end of the address, straight after `.html`:

```
?dpr=0.5&meshMaxMs=4&meshMinMs=1&gaiusRenderFast=0&gpuPacing=0&spPrewarm=0&totalShadowMB=128&singleShadowMB=32
```

Press Enter, then bookmark the page so you never have to type it again.

| Setting | What it does |
|---|---|
| `dpr=0.5` | Renders at half resolution, a quarter of the pixels. **Biggest FPS boost on weak laptops.** Too blurry? Use `0.6` or `0.75`. |
| `meshMaxMs=4&meshMinMs=1` | Stops chunk building from hogging the frame. This is the cause of "it lags when I walk or fly". |
| `gaiusRenderFast=0` | Turns off a "fast CPU" mode that wrongly switches on for many weak 4-core and 8-core Chromebooks. |
| `gpuPacing=0` | Turns off a frame pacer that makes frame timing uneven. |
| `spPrewarm=0` | Stops the game pre-loading the whole singleplayer server (91 MB) while you sit on the world menu. Saves a lot of RAM. |
| `totalShadowMB=128&singleShadowMB=32` | Caps extra graphics-data copies kept in RAM (the default allows up to 1 GB). If you see missing or flickering blocks, change to `256` and `64`. |

**Never add** `diag=`, `glErrors=1`, `glStats`, `preserveDrawingBuffer=1` or `chunkRegions=0`. They make it much slower.

### ☐ 2. Change these in-game settings

| Setting | Set to | Why |
|---|---|---|
| Render distance | **5–6** (4 if still laggy) | Chunk work grows with distance². 12 → 6 is about **3.7× less work** |
| Simulation distance | **5** | less work for the singleplayer server |
| Graphics | **Fast** | |
| Smooth lighting | **Off** | makes chunk building cheaper |
| Biome blend | **Off (1×1)** | makes chunk building much cheaper |
| Clouds | **Off** | |
| Particles | **Minimal** | |
| Entity shadows | **Off** | |
| Mipmap levels | **0–1** | less GPU memory |
| VSync | **On** | the game then paces its frames to the screen refresh |
| Max framerate | your screen's rate (usually 60) | stops wasted frames |
| Shader packs | **None** | far too heavy for weak GPUs |

Also **avoid Litematica schematics**, which run a second chunk builder, and use **voice chat only when you need it**, since
the mic runs on the same busy thread.

### ☐ 3. Before you play

- **Close other tabs and apps**, especially video and other games. Restarting Chrome first gives the most free memory.
- **Plug in your charger and turn battery saver off.** Power-saving modes can slow the CPU (general laptop advice, not
  specific to this game).
- **Keep the game tab in front.** Chrome's Memory Saver can unload background tabs, and the game slows itself down when hidden.
- **Only open one copy.** A second tab doubles the memory needed.
- **Multiplayer servers are lighter than singleplayer.** Singleplayer also runs the whole Minecraft server inside your
  browser *(G-1)*.

---

## Part 2: Fix the symptom you see (players)

| What you notice | Likely cause | What to do |
|---|---|---|
| **Stutters when walking or flying** but fine when standing still | chunk building on the main thread *(C-2)* | `meshMaxMs=3`; render distance 4–5; Biome blend off |
| **Low FPS all the time**, even in menus | GPU too slow for the resolution *(R-11)* | lower `dpr` to `0.5` (or `0.4`) |
| **Small hitch the first time a sound plays** (explosion, new mob) | each sound is decoded the first time it plays *(L-6)* | it goes away once the sound has played once; nothing else to do yet |
| **"Aw, Snap!" or crash while loading** | boot needs about 0.7–1.0 GB of free memory *(M-1)* | restart Chrome, close everything, try again. If it keeps happening, it needs the Part 3 fixes |
| **Crash on the world list or when opening a world** | the server pre-load and world start need extra RAM | `spPrewarm=0`; lower render distance *before* joining |
| **Mobs, crops or block breaking feel slow in singleplayer** (but FPS is fine) | the built-in server is slow *(G-1)* | simulation distance 4–5, or play on a multiplayer server |
| **Voice chat crackles or cuts out** | mic processing shares the busy main thread *(L-7)* | lower render distance; close the voice chat menu when not talking |
| **Gets slower the longer you play** | the sound cache grows and memory fills up *(L-6, M-5)* | save and reload the page every hour or so |
| **Missing or flickering blocks after using the URL** | the shadow cap is too small | change to `totalShadowMB=256&singleShadowMB=64` |

---

## Part 3: Small edits to `Unstable Client.html` (maintainers)

**Keep a backup of the original file before editing.** Make one change at a time and test it. Line numbers refer to the
current file. If a change is made higher up in the file, the line numbers below it shift.

| # | Change | Where | Effect | Ref |
|---:|---|---|---|---|
| 1 | **Auto low-memory profile.** Add a new `<script>` right after line 4 (`<meta charset="utf-8">`) with the code below | new, after L4 | Part 1's URL applied automatically on ≤ 4 GB devices | new |
| 2 | **Stop the 100-times-a-second timer.** Store the `setInterval` handle and `clearInterval` it once the bridge is patched and no ports are pending | L1342 | −100 wake-ups/s on the game's thread | C-5 |
| 3 | **Decode payloads into one right-sized buffer.** Allocate `new Uint8Array(size)` from `data-gaius-size` instead of `text.length * 2` per chunk. Release each chunk string after use | L1146–1178 | **−135 MB** at load (measured) | M-2 |
| 4 | **Don't decode the server payload at load.** Remove `payloadBlob("server")` at L1350; create it the first time singleplayer starts (inside the `Worker.prototype.postMessage` hook, L1358) | L1350, L1358 | −100+ MB load peak; faster to the menu | M-2 |
| 5 | **Free the 152 MB game module Blob after it loads.** `URL.revokeObjectURL(classesUrl)` right after `runtime.load(classesUrl)` | L4747–4749 | **−152 MB** for the whole session | M-5 |
| 6 | **Lower the default shadow caps** from `256`/`1024` MB to `32`/`128` | L1564–1572 | bounds up to 1 GB of copies | R-4 |
| 7 | **Let auto-resolution go below 1×** by stepping `window.__gaiusUserRenderScale` down to 0.5 when FPS is low. The minimum DPR is clamped to 1.0, so this is the only way | `maybeDegradeResolutionForFps`, L1820 | weak GPUs drop resolution automatically | R-11 |
| 8 | **Cheaper FPS counter.** Use `samples.slice(0, sampleCount).sort()` instead of `Array.from(...).sort((a,b)=>a-b)` | L1932 | removes a once-a-second hitch | G-4 |
| 9 | **Merge the four 100 ms UI timers** (L5116, L9462, L9939, L10028) into one 250 ms timer that only touches the page when the screen changes | those lines | −30 wake-ups/s | L-1 |
| 10 | **Replace the `localStorage` heartbeat** (every 3 s) with `navigator.locks.request(...)` | L4440–4466 | no synchronous storage writes during play | L-1 |
| 11 | **Raw mouse input:** call `requestPointerLock({unadjustedMovement: true})`, with a fallback if the browser refuses | wrapper, before game start | smoother aim (no OS mouse acceleration) | L-5 |

Full copy-paste code for 2, 3, 5, 7, 8, 10 and 11 is in `PERFORMANCE_AUDIT.md` §8.1.

**Code for #1 (auto low-memory profile):**
```html
<script>
  // Low-memory profile: on devices reporting 4 GB of RAM or less, add the Part 1 tuning parameters
  // unless the user already chose their own. Must run before anything reads location.search.
  (() => {
    const lowMem = (navigator.deviceMemory || 8) <= 4;
    if (!lowMem) return;
    const u = new URL(location.href), p = u.searchParams;
    const set = (k, v) => { if (!p.has(k)) p.set(k, v); };
    set("dpr", "0.6"); set("meshMaxMs", "4"); set("meshMinMs", "1"); set("gaiusRenderFast", "0");
    set("gpuPacing", "0"); set("spPrewarm", "0"); set("totalShadowMB", "128"); set("singleShadowMB", "32");
    if (u.search !== location.search) history.replaceState(history.state, "", u);
  })();
</script>
```
It works because every reader parses `location.search` when it runs. The launcher's `urlParams` is created at L1448, and the
in-game code reads the URL at call time.

---

## Part 4: Bigger changes (whoever builds the game)

These need the Java sources and the TeaVM build. They are not possible by editing the HTML. They are ordered by how much they
help for the effort:

1. **Strip the WebAssembly debug-name section.** It is 50.7 MB of the 152 MB module and only used for readable crash
   traces. Measured savings: −50.7 MB memory, −7.8 MB download. *(M-3)*
2. **Turn off packet compression for the built-in server** (`network-compression-threshold=-1`). Today every chunk is
   compressed and decompressed with slow pure-Java zlib just to pass between two parts of the same browser tab. *(C-4)*
3. **Stop TeaVM emitting the do-nothing `wrapInt`/`unwrapInt` calls.** 61% of the calls between the game and WebGL do
   nothing. *(R-1)*
4. **Trim the asset pack:** load only the selected language (−5.1 MB), remove 1,078 duplicate files (−0.85 MB), keep
   server-only data out of the client, and keep the pack compressed instead of fully unpacked in RAM (up to −80 MB). *(M-6)*
5. **Compile the singleplayer server to WebAssembly too.** In JavaScript, every 64-bit number is a slow BigInt. This is the
   big fix for singleplayer lag, slow chunk loading and lighting. *(G-1)*
6. **Decode sounds with the browser's built-in decoder,** keep them on the JavaScript side, and cap the sound cache. This
   fixes first-play hitches and memory growth. *(L-6)*
7. **Run each frame inside `requestAnimationFrame`,** not in a separate task after it: one frame less input lag and steadier
   timing. *(R-7)*
8. **Bake base-vertex into indices** and avoid buffer readbacks: fewer random stalls. *(R-3, R-4)*
9. **Mic capture in an AudioWorklet** instead of `ScriptProcessorNode`. *(L-7)*
10. **Build chunk meshes in a Web Worker.** This is the browser version of what Sodium's threads do on PC, and it removes
    walking lag at its root. Porting Sodium's chunk mesher and compact vertex format into the existing region renderer
    helps further. *(C-6; `CHROMEBOOK_AND_SODIUM.md` §3 and §7)*

---

## What to expect (rough estimates, not measured on real hardware)

| After doing… | Smoothness | Crashes |
|---|---|---|
| Part 1 (URL + settings) | big improvement on weak laptops, mostly from lower resolution, less chunk work per frame and shorter render distance | fewer, from lower memory use in game |
| + Part 3 | fewer hitches (timers, FPS counter, pacing) | **load memory peak about 300–400 MB lower**, so 4 GB devices are much more likely to start |
| + Part 4 | singleplayer much smoother; chunk loading without lag spikes | steady memory over long sessions |
