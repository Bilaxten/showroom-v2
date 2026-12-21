# Engineering notes

Deep dive behind the [README](../README.md): speed, visual quality, customer-facing UX and quality operations. Every claim names the file, script or measurement that backs it and, where there is one, the command that reproduces it. The code described is commit `98946e5` of the working repository (branch `showroomv2`), which is the code of this repository. `98946e5` is `dc6ead6` plus the section-cut and Dimensions-button fixes (2, 3); `dc6ead6` is `c9f0006` plus the cold-start change (1.10). Which numbers come from which commit: the **Firefox and WebKit counts and Lighthouse are from `f217f2e`** (2026-12-19, macOS, Apple M5 Pro, headless browsers); the **real-device runs and the fast-tier count (777 checks) are from `86864ec`** (2026-12-21, see 4.4 and the evidence index); the **JavaScript budget is from `98946e5`** (248.4 kB; 247.9 kB at `dc6ead6`, 247.8 kB at `c9f0006`); the **cold-start numbers (1.10) are from `c9f0006` against the first build with the worker, and from the Samsung A32 on the published build**; the **test results of 2026-12-21 are from `98946e5`** (Windows, Chromium; Firefox and WebKit full suites were not repeated on it); the **download-speed measurements (`speed.txt`, `before.md`, `after.md`) are from the older commit `53b6002`** on another PC and were not repeated. Commits after `53b6002` changed the per-frame ray tests (`src/blockRaycast.ts`), the header and the product switch, and also changed the story page's frame time on phones, the Hangar's scale figure, the way the rooms are built, the dressing of both rooms, the rounded nacelle shell, the intro turn and the first load of a second visit (see 2, 1.5 and 1.9).

Contents: [1. Speed](#1-speed) · [2. Visual quality](#2-visual-quality) · [3. Customer feel and sales UX](#3-customer-feel-and-sales-ux) · [4. Quality operations](#4-quality-operations) · [Appendix: reference](#appendix-reference)

Evidence files referenced below are in [`docs/evidence/`](evidence/): `final/` (logs of the final run on `f217f2e`: `smoke.txt`, `landing.txt`, `product2.txt`, `switch.txt`, `lite.txt`, `scroll.txt`, `firefox.txt`, `webkit.txt`, `build.txt`, `lighthouse.txt`, with an [index](evidence/final/README.md); and `speed.txt`, which is older, from `53b6002`), `speed/` (`before.md`, `after.md`, raw JSON, `lite-strip.png`). The QA punch lists, the two Factory critiques and the logs of earlier rounds stay in the owner's working notes and are not part of this repository; where a section below names them, it says so.

---

## 1. Speed

### 1.1 Method

All download-speed numbers come from one scripted harness, `scripts/speed-profile.mjs`: Chromium with the GPU flags (`--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist` on the Windows PC that took the `53b6002` numbers, so no software rendering), network and CPU throttling over the DevTools protocol, a local brotli server (`scripts/speed-server.mjs`) that sends the live host's cache headers, a cold run (empty cache) and a warm run (second visit) per profile, medians of 3 runs. The profiles are emulated; no real phone was used for these numbers. "First live model" is `body[data-state=ready]`: a live model is drawn and the intro is usable. "Full model in place" is the end of the swap from the light to the full model.

| Profile | Network | CPU and screen |
|---|---|---|
| desktop | none | 1x, 1440x900 |
| medium (10 Mbit/s) | 10 Mbit/s down, 5 up, 40 ms RTT | 1x, 1440x900 |
| medium-phone | same link | 4x slower, 390x844 at 3x, touch |
| 3g | Fast 3G, 1.6 Mbit/s, 562 ms RTT | 1x |
| phone (slow phone) | Slow 4G, 1.6 Mbit/s, 150 ms RTT | 4x slower, 390x844 at 3x, touch |

Reproduce:

```sh
npm run build
node scripts/speed-profile.mjs --profiles desktop,medium,medium-phone,3g,phone --runs 3 --no-switch --out speed.json
node scripts/speed-report.mjs speed.json                          # markdown tables
node scripts/speed-soft.mjs                                       # product switch and hidden-copy timing
CACHE=immutable node scripts/speed-profile.mjs --profiles 3g,phone --runs 2   # long-lived cache headers
LH_RUNS=3 node scripts/lighthouse.mjs                             # Lighthouse mobile, medians
```

The published version is measured the same way from a build of its commit (`cd1dcbe`); `docs/evidence/speed/before.md` is that run. Caveat recorded in `after.md`: the PC was loaded by other jobs during some runs, so absolute numbers carry noise of about 100 ms, more on the 3g and phone cold runs.

### 1.2 Results

Cold open, interactive. These tables are from `53b6002`; they were not repeated on `f217f2e`. Sources: `docs/evidence/final/speed.txt` (`53b6002`), `docs/evidence/speed/before.md` (published version).

| Profile | Published (`cd1dcbe`) | `53b6002`: first live model | `53b6002`: full model in place |
|---|---:|---:|---:|
| desktop | 527 ms | 288 ms | 288 ms |
| medium | not measured | 865 ms | 1.21 s |
| medium-phone | not measured | 1.50 s | 2.02 s |
| 3g | 7.2 s | 4.81 s | 7.46 s |
| phone | 7.5 s | 4.35 s | 6.65 s |

Warm open (second visit), interactive:

| Profile | Published | `53b6002` |
|---|---:|---:|
| desktop | 641 ms | 201 ms |
| medium | not measured | 379 ms |
| medium-phone | not measured | 859 ms |
| 3g | 3.7 s | 2.49 s |
| phone | 3.4 s | 1.19 s |

Transfer on a cold open: 1.18 to 1.20 MB at `53b6002` (both models), 1.03 to 1.06 MB for the published version. First paint of the poster or the name on 3g and phone is unchanged (about 1.65 s and 1.2 s).

How the speed work added up, from the notes in `after.md` (each step measured against the one before, on the loaded PC, so only large differences mean something):

| Step | What `after.md` records |
|---|---|
| Early fetch, content-hash URLs, background prefetch, hidden copy (branch `v2-speed`) | warm loads about 2x faster; GLB request start on Fast 3G from 2.8 s to 0.6 s; cold 3g 7.2 s to 6.5 s, phone 7.5 s to 7.2 s; product switch from 0.9 to 1.1 s (reload) to 0.18 s |
| Light model first (still `v2-speed`, commit `d868525`) | first live model on 3g 6.5 s to 4.5 s, phone 6.2 s to 4.6 s; full model later by 2.2 s on 3g and 1.3 s on the phone profile |
| Merge of flow and factory, then the load order change in `53b6002` | numbers in the table above |

### 1.3 The 5-second bar and the 10 Mbit/s baseline

The requirement says "first open under 5 seconds on a medium-speed connection". We treat 10 Mbit/s as medium and also publish Fast 3G and the slow phone profile.

- 10 Mbit/s, `53b6002`: first live model 0.87 s, full model 1.21 s; with the phone CPU profile 1.50 s and 2.02 s. All under 5 s.
- Fast 3G and slow phone, first live model: 4.81 s and 4.35 s, under 5 s. The margin on Fast 3G is 0.2 s, inside the noise of this harness. The full model is above 5 s on both (7.46 s, 6.65 s).
- The published version's `before.md` has no 10 Mbit/s profile. An older baseline from the version 1 build (headless Chromium with a GPU, RTX 3060, 10 Mbit/s down, 5 up, 40 ms RTT, median of 3, brotli) read ready at 1.9 s on desktop and 3.0 s on a simulated phone (4x CPU). A second measurement of v1 on another machine (Apple M5 Pro, a server without GLB compression) read 4.07 s on desktop and 7.06 s on the phone proxy, and 4.30 s with a brotli server that compresses the GLB. That spread is why the harness serves with the live host's headers and why the README's deployment advice is to verify `content-encoding: br` on the `.glb` with `curl -sI`.

### 1.4 The trade-off of the light model

The first live model is a light copy: `scripts/make-lite.mjs` writes `public/products/<id>/model-lite.glb` from each full model during `prebuild`. Same node names, hierarchy and transforms (explode groups, variants, animations and parts keep working); meshes simplified to about a tenth of the triangles with meshopt; textures cut to 384 px WebP. Sizes from `docs/evidence/final/build.txt`:

| Product | Full | Light | Triangles (light of full), `after.md` |
|---|---:|---:|---|
| turbofan | 1,156.7 kB | 215.8 kB | 25.7k of 244k |
| pump set | 982.2 kB | 233.0 kB | 10.0k of 79.2k (current model) |

The cost is stated in the README and repeated here. The full model arrives later than in a build without the light model, because both models and the page share the link. Same harness, same PC, from `after.md`: without the light model the full model was in place at 6.5 s (3g) and 6.2 s (phone); with it, 7.46 s and 6.65 s at `53b6002`. Against the published version, 3g is 0.26 s later and the phone profile is 0.9 s earlier. Until the swap, the visitor sees the light model; explode, X-ray, part cards and selection work on it and carry across the swap. Save PNG waits for the full model (`app.lod.whenFull`).

The swap (`src/app/lod.ts`, `Rig.prepare`, `Rig.swapParts`) is sliced: materials in three frames, shaders compiled ahead with `renderer.compileAsync` (no new program is created), then the parts go in over three frames in groups of equal triangle count. The worst frame around the swap (`swapGap` in `speed.txt`): 7 ms on medium and 3g, 56 ms on medium-phone, 49 ms on phone. The two phone-CPU values are above the 50 ms line for one frame; `after.md` records that the one-task swap measured 139 to 167 ms there. A frame strip of the swap on the phone profile, one frame per 0.5 s, is `docs/evidence/speed/lite-strip.png`: no pop or flicker is visible and no text appears.

On Data Saver or a 2g connection the light model is fetched first and the full model starts only after it; embeds use the same path. `scripts/smoke-lite.mjs` (22 checks, 22/22 on `f217f2e`, `docs/evidence/final/lite.txt`) covers: light model first on a throttled link, an invisible swap with no new shader program and no camera change, no loading text anywhere, Inspect and a part card working before the swap, Save PNG queued until the swap, a warm visit skipping the light model, and a full model that never arrives leaving a working viewer.

### 1.5 Load order

What happens, in order, on a cold open (`index.html` inline boot script, `src/app/prefetch.ts`, `src/main.ts`):

1. At the first parse the page starts the `product.json` download from a manifest baked into `index.html`.
2. The first screen paints: the poster and the product name. The name is the largest-paint entry.
3. One frame after that paint (`requestAnimationFrame` then `setTimeout` in the `painted` promise; a 1.2 s fallback if the browser reports no entry) the light and full model downloads start. The first screen gets the link to itself first.
4. The viewer is built on whichever model arrives first.
5. After the light-to-full swap, the Hangar or Factory room and the airflow layer are prepared (`environment.preload()` waits for `lod.whenFull`), so their shader compiles do not share frames with the swap.
6. The other product's files are fetched, one at a time at low priority, after the visitor's first input (`pointerdown`, `keydown`, `wheel`, `touchstart`) or after 10 s without input (`IDLE_MS` in `prefetch.ts`), then at the next idle moment. Then the hidden copy of the other product is built (`src/app/peer.ts`). Nothing in this step runs on Data Saver, 2g, below 4 GB device memory (`navigator.deviceMemory`), in a hidden tab or in an embed.

This order is what `53b6002` changed (`git show 53b6002 --stat`). Its `scripts/smoke-switch.mjs` checks (33, all green on `f217f2e`, `docs/evidence/final/switch.txt`) cover the switch with and without the hidden copy. Two later changes touch the first load. A second visit starts on the cached full model: when the full model is in the cache, `src/loader.ts` waits up to 40 ms for it instead of starting on the light copy, so there is no swap at all. And the Hangar and Factory rooms are built in small steps, one per idle slot (see 2). Their effect on the speed tables is not measured; the one comparison on the final machine is Lighthouse (1.9).

### 1.6 Initial JavaScript budget

`npm run build` runs `scripts/size-report.mjs`, which sums the gzip size of everything a first visit's `index.html` loads or preloads (`scripts/build-stats.mjs`) and exits with an error above 250 kB (`scripts/size-report.mjs:23`). The same figure is written to `dist/build-stats.json` and read by the About panel, so the number on screen cannot drift from the build.

| Build | Initial JS, gzip |
|---|---:|
| Published (`cd1dcbe`) | 211.9 kB |
| Speed branch (modulepreload of loader, decoder, environment chunks counted) | 238.7 kB |
| With the light model | 239.8 kB |
| Merge with flow and factory | 241.8 kB |
| `53b6002` | 244.5 kB (`53b6002`) |
| `f217f2e` | 245.7 kB (`docs/evidence/final/build.txt`, last line) |
| `c9f0006` | 247.8 kB (last line of `npm run build`) |
| `dc6ead6` | 247.9 kB (last line of `npm run build`) |
| `98946e5` | **248.4 kB** (last line of `npm run build`) |
| Budget | 250 kB |

The headroom at `98946e5` is 1.6 kB (2.1 kB at `dc6ead6`, 2.2 kB at `c9f0006`, 4.3 kB at `f217f2e`, 5.5 kB at `53b6002`). The factory room and its dressing, the Hangar's ground equipment, the worker and the pipework are lazy chunks and are not in this figure. The scroll story page is its own entry: about 209 kB gzip to its first frame (working repository notes).

### 1.7 GLB optimisation

`scripts/optimize-model.mjs` (gltf-transform): dedup, weld, prune, per-mesh simplification by regex rule file, texture resize and WebP, Meshopt compression, node hierarchy kept because `product.json` addresses nodes by name.

| Asset | Raw | Transfer | Notes |
|---|---:|---:|---|
| `public/products/turbofan/model.glb` | 1,184,484 B | 667,695 B in the speed harness (`glbTransfer` in `speed.txt`) | 71 nodes, 53 meshes, 14 materials, no textures; meshopt + quantization |
| `public/products/pump-set/model.glb` | 1,000,492 B | | 22 nodes, 18 materials, 4 WebP textures, 3 material variants (`KHR_materials_variants`), clear-coat and specular extensions |
| `public/env/studio.hdr` | 27,550 B | | 128x64; the prefilter blurs the light anyway |
| `public/env/factory-worker.glb` | 117,564 B | | 26,766 triangles, one mesh with vertex colours; lazy, with the Factory |

The turbofan source scene held three copies of the engine; the pipeline matches each mesh of the other two to an exact twin by vertex hash and drops it (about 370k duplicate triangles): `scripts/model/build-turbofan.mjs`. The pump is generated in code, so it has no source file to shrink. Both are verified with `node scripts/model/inspect-glb.mjs <model.glb>`.

Compression formats: Meshopt is the default; Draco and KTX2 are supported by the script and by the loader but their decoders are only fetched when a GLB's extension list asks for them. The shipped GLBs use Meshopt, and WebP for the pump's four textures, so no KTX2 transcoder is downloaded.

### 1.8 Early fetch, content-hash URLs, modulepreload, soft switch

- **Manifest baked at build time.** `vite.config.ts` plugin `speedManifest` writes a few hundred bytes into `index.html`: per product the model file, the light model file, a short SHA-1 content hash of `product.json`, the models and the posters, and the poster prefix. The inline script starts the downloads without waiting for `index.json` then `product.json` (GLB request start on Fast 3G from 2.8 s to 0.6 s, `after.md`).
- **Content-hash cache URLs.** Files are requested as `file?v=<hash>` with `cache: 'force-cache'`. The host sends `max-age=0` for the un-hashed names, so without this a warm visit revalidates every file; with it a warm visit makes no round trip and a changed model gets a new URL (`index.html`, `src/app/prefetch.ts`).
- **Modulepreload.** Plugin `bootPreload` adds `modulepreload` links for the glTF loader, meshopt decoder, environment and HDRI loader chunks, and a `preload` for `env/studio.hdr`.
- **Poster crossfade.** `scripts/make-posters.mjs` renders a still of each product from the real renderer for four screen shapes (phone, portrait tablet, desktop, embed), webp stills (`ls -l public/poster/`). The loader shows the poster at once and crossfades to the live canvas.
- **Soft switch.** `src/app/peer.ts`: a hidden same-origin iframe holds a second, fully booted copy of the other product (model, hotspots, parts list, cards, configurator built, shaders compiled, frame loop paused). Choosing the other product shows it with a 180 ms crossfade and pauses the first copy. The environment (studio, hangar, factory) is applied before the copy is shown: a product keeps a room only if it lists it, otherwise it opens in the Studio; a copy whose wanted room is not built yet is not shown and the switch falls back to a reload. Measured on `53b6002`: 187 ms on desktop and 181 ms on the phone profile, copy ready 6.5 s and 5.3 s after the first input (`scripts/speed-soft.mjs`). Cost: one more WebGL context and scene in memory, paused.

Decode and compile are not the bottleneck (desktop, unthrottled, `after.md`): meshopt decode 12 to 25 ms, shader compile of 6 programs about 40 to 80 ms, environment (HDR load and PMREM) 50 to 100 ms.

### 1.9 Lighthouse

`LH_RUNS=3 node scripts/lighthouse.mjs` runs Lighthouse mobile (simulated Slow 4G) against `dist/` three times and prints per-run lines and medians. For `f217f2e`, on macOS (Apple M5 Pro), headless, 2026-12-19: performance 89, LCP 3.65 s, TTI 5.22 s, FCP 0.90 s, TBT 75 ms, 1818 kB in 25 requests (median of 3; runs: 89 / LCP 3.65 s / TBT 75 ms, 89 / 3.64 s / 65 ms, 89 / 3.65 s / 88 ms; `docs/evidence/final/lighthouse.txt`). The version before (`c1fa09c`), measured the same way on the same machine: 89, LCP 3.65 s. The earlier figures in this repository's history (78 on `53b6002`, 76 to 80 for the published version) come from another PC and are not comparable. A first run in a fresh browser scores lower than a later one, and a loaded machine scores much lower (a single run on a loaded machine read 54 and is not counted). Google's own PageSpeed service runs on other hardware and can give another score. `LH_SOFTWARE=1` runs the same without a GPU, closer to how a remote service renders.


### 1.10 Cold start: parallel program links, room textures in a worker

**Cause.** Two things held the page in the first seconds. The first frame linked shader programs one after another, because modules installed after the pre-compile had added lights and materials, so the programs compiled earlier no longer matched. And the background room (Hangar or Factory) painted its big textures on GPU-backed 2D canvases, which blocked the GPU process while the visitor was already looking at the model.

**Change.** The programs are linked in parallel after all modules are installed (`src/main.ts`, `src/stage.ts`). The room's big textures are painted in a Web Worker on OffscreenCanvas (`src/app/room-paint/`). When there is no worker, when it reports an error, or when it is silent for 8 s, a main-thread fallback paints one texture per step. The silence timeout itself was not exercised in a test. The published commit also splits one floor step in two; that split was not re-measured on the PC.

**Windows PC (RTX 3060), headless Chromium, cold cache, local server, 2 runs each, `c9f0006` to the first build with the worker.**

| Measure | Product | `c9f0006` | with the worker |
|---|---|---|---|
| Time to ready, normal CPU | engine | 1.79 / 1.82 s | 1.25 / 1.33 s |
| Time to ready, normal CPU | pump | 3.43 / 2.75 s | 1.65 / 1.63 s |
| Longest frame gap after ready, normal CPU | engine | 188 / 229 ms | 90 / 97 ms |
| Longest frame gap after ready, normal CPU | pump | 285 / 257 ms | 0 / 63 ms |
| Longest frame gap after ready, 4x CPU slowdown | engine | 243 / 201 ms | 118 / 111 ms |
| Longest frame gap after ready, 4x CPU slowdown | pump | 285 / 292 ms | 90 / 90 ms |

0 means no gap above the 50 ms threshold.

**Samsung A32** (Chrome, page served from the PC over USB, download cache off, the phone's shader cache not cleared), 3 runs each, published build against `c9f0006`. Longest gap while opening: engine 567 to 666 ms before, 300 to 417 ms after; pump 750 to 1150 ms before, 283 to 684 ms after. After opening, the engine's gaps are about the same (150 to 183 ms before, 117 to 250 ms after). The Hangar is ready after about 12 s on both builds. The real iPad has not run `dc6ead6` or `98946e5`; the A32 has not run `98946e5`.

**Picture.** Hangar and Factory compared with `c9f0006`: no visible change. The mean pixel difference is 0.52 and 0.10 of 255; the differing pixels are moving edges and hotspot markers.

---

## 2. Visual quality

| Topic | What is done | Evidence |
|---|---|---|
| Tone mapping | ACES filmic, exposure 0.9 (1.0 clipped the nacelle and fan face to flat white in the studio) | `src/stage.ts:180-181` |
| Image-based light | Studio HDRI from Poly Haven (CC0), 128x64 to keep the file at 27 kB; satin metal materials | `public/env/studio.hdr`, `scripts/make-env.mjs`, `src/materials.ts` |
| Key light and shadows | One soft key with a shadow map, refreshed on a schedule (the spinning fan does not need 60 shadow passes a second), a lower resolution on weak devices; a faint cool rim light; no coloured lights | `src/stage.ts` |
| Contact shadow | A baked radial gradient under the model plus a floor that only receives the key light's shadow (`ShadowMaterial`) | `src/stage.ts` |
| Light per mode | Exploded raises the rim so loose parts separate; X-ray dims the environment and raises the rim that draws the edges of ghosted shells; focus lights the selected part; hot gas adds a faint warm tint. Only intensities change, so nothing recompiles | `src/app/lighting.ts` |
| X-ray and cutaway | Housing parts fade to a ghost (depth write off); casing parts are removed in Cutaway; a live clipping plane for the section cut also cuts the airflow layer and the explode view. Fix at `98946e5`: section cut without X-ray showed dark fragments on the engine's nacelle at almost every cut value: the flat cut-face caps were also drawn for parts the plane never reaches, and there they fought the thin inner skins at nearly the same depth. Now a cap exists only on a part the plane reaches, the part's own back faces are dropped there through a uniform in the already compiled shader (no recompile), and the cap sits a few depth steps back. Checked at 12 cut values on both products, plus X-ray and Cutaway, five cameras, explode 0 and 50, the rooms and the light model. A new smoke check renders the cut twice with a tiny camera nudge: the old build scores 2.4 to 3.9 on the difference, the new one 0.02. | `src/app/viewmode.ts`, `src/app/section.ts` |
| Airflow (turbofan) | Thin lines with light travelling along computed paths, long fading tails, a soft hot core jet, a faint heat haze; haze off on coarse pointers and with reduced motion; a frame-time guard drops the haze first, then lines. Operating regimes scale speed (idle 0.3, cruise 1.5, takeoff 4.2). Stated on screen as an illustration | `src/airflow.ts`, `src/flowLayer.ts`, `src/flowShading.ts`, `src/app/regimes.ts` |
| Water flow (pump) | Streamlines through the suction pipe, the impeller eye, the impeller and volute, and out through the discharge flange, built from the loaded model's flange nodes. Visible outside the casing in Normal and inside in X-ray and Cutaway; speed follows the motor size option. An illustration, not CFD | `src/waterFlow.ts`, `product.json` `flow` |
| Water in the real pipes (Factory) | In the Studio the water runs through faint ghost pipe stubs. In the Factory the ghost stubs are replaced by the scene's own pipes: `buildPipework` returns the centre lines of the suction line (floor collar, bend, flange face) and the discharge line (flange face, riser through the valve, bend, run to the wall), and the streamlines follow them. The pipes turn see-through while the water shows. Switching Studio and Factory re-routes the lines live | `src/app/factory-parts/pipework.ts`, `src/app/environment.ts` (`setStubs`), `src/waterFlow.ts` |
| Hangar | Procedural maintenance hangar: epoxy floor with bay lines, a door onto dim daylight, roof trusses, the engine under a swept aircraft wing, and the same 1.8 m worker as the Factory for scale. Canvas textures and merged primitives. Dressed with static low-poly ground equipment, all original work: parked airliners, passenger stairs trucks, ground vehicles, tool chests and pegboard tool walls, about 24k triangles in 4 draw calls, no animation, dark and matte so the engine stays the subject. Built hidden in small steps and compiled in idle slots so the switch is immediate: `buildHangar` awaits a `pause` between each large canvas and each merged group, because built in one piece it held a frame for about 100 ms while the intro's model was turning (comment in `src/app/hangar.ts`; the Factory is built the same way) | `src/app/hangar.ts`, `src/app/hangar-parts/` (`ground.ts`, `ground-kit.ts`, `ground-vehicles.ts`, `ground-tools.ts`), `src/app/environment.ts` (`breathe`), `public/env/README.txt` |
| Factory | A pump room: worn keep-clear line, plinth, block-and-cladding wall with a window band, flanged suction and discharge lines whose flanges are read from the model (face, bolt circle, size) and checked against the GLB bounds by the smoke test, a gate valve, a gauge, a flexible conduit that follows the chosen motor size. Dressed as a pump room, all original work: a standby pump, a wall header with valves and a strainer, switchgear, a workbench and a tool wall, a sump with a rail, a hoist; about 55k triangles in the room, static, the phones leave out the smallest items | `src/app/factory.ts`, `src/app/factory-parts/` (`dressing.ts`, `pipework.ts`), `scripts/smoke-product2.mjs` |
| Scale figure in the Hangar and the Factory | One worker in a hard hat for both rooms, scaled to exactly 1.8 m from its own bounding box, feet on the floor, tinted grey (CC BY 4.0, "Construction Worker" by katelaruine, baked to one static pose, 117,564 B). One loader (`loadFigure`, `figureGeometry`) serves both rooms; the file is a lazy part of whichever room is built first. If it cannot be fetched, a plain dark box of the same height stands in. Credit in the corner line while a room is up, in About and in the PNG export, from `credit.environment` of each product | `src/app/hangar-parts/figure.ts`, `src/app/factory.ts:355-362`, `src/app/hangar.ts:295-303`, `scripts/bake-worker.mjs`, `public/env/factory-worker.glb`, `public/env/README.txt` |
| Rounded nacelle | The turbofan's outer shell meshes (`model.round` in `product.json`) have few segments round the ring, so a close view showed straight facets on the outline. After the full model loads, each triangle is split in four twice (once on touch screens), and every new point is put on the curve the vertex normals describe. The original points stay where they are, so anchors and dimensions do not move. It adds about 23k triangles, takes about 13 ms and downloads nothing; the light copy is not rounded | `src/roundShell.ts`, `src/loader.ts`, `public/products/turbofan/product.json` |
| Intro turn on time | The slow turn of the intro runs on time, not on frames. The frame time is smoothed, so a 120 Hz screen turns at the same speed as a 60 Hz one, one late frame is made up over the next ones instead of in a leap, and a steadily slow device still turns at the right speed | `src/stage.ts` (`turnDt`) |
| Restraint | No post-processing: no composer, no bloom, no glow. Highlight is an accent tint plus a constant-width outline with the rest dimmed to 40 % | `grep -rn "EffectComposer\|UnrealBloom" src` prints nothing |
| Procedural pump | The whole pump set is code: 15 parts, every edge chamfered so highlights catch, a perforated coupling guard (alpha-tested), channel-steel baseplate with grout holes and anchor lugs, PBR hierarchy; its four small textures are generated by the script, no image file is stored | `scripts/model/build-pump-set.mjs` (690 lines); run `node scripts/model/build-pump-set.mjs out.glb` |
| Performance of the look | Frame cost with vsync and the frame limiter off, x-ray with airflow on: 1.5 ms (v1) vs 1.6 to 1.7 ms (v2) on an RTX 3060; adaptive resolution on weak touch GPUs (Samsung A32: 24.6 to 29.2 fps). Measured on an earlier build, not repeated on `f217f2e`; the frame rates on the real A32 for `86864ec` are in 4.4 | `node scripts/perf-frames.mjs <url>`; item 6 of the round 3 punch list (working notes, not in this repository) |

Method for visual decisions: render, look at the screenshots or frames, let other models critique them where the scene is new, change, render again. Example trail for the Factory is in 4.6.

---

## 3. Customer feel and sales UX

| Feature | Behaviour | Code and check |
|---|---|---|
| No blocking tutorial | Opens on the model and one **Inspect** button. A one-line hint fades after the first drag or zoom and stays away (`localStorage`). No tour starts by itself | `index.html`, `src/ui.ts`; `scripts/smoke.mjs` |
| Poster, not a loading screen | A pre-rendered poster, the product name and a 2 px progress line; no loading copy. `smoke-lite` checks that no loading text appears while the light model is shown | `index.html`, `scripts/smoke-lite.mjs` |
| Product switcher (round 2, header change) | The product name is plain text (the page heading) and the product chips sit under it, the current one marked; one tap switches (up to 3 products, every size). From 4 products on, and on a phone held sideways, a bordered "Change product" button opens a short menu and the Parts panel steps down while it is open. The switch is a soft switch when the hidden copy is ready, a reload otherwise. The Studio / Hangar (or Factory) switch is centred in the header row | `src/app/switcher.ts`, `src/app/peer.ts` |
| Parts and Configure tabs (round 2) | Left panel on desktop and tablet: "Parts | Configure" tabs (native `role=tablist`). Phone: the bottom sheet has a Configure tab, shown only for a configurable product. Collapsing the panel is one state for both tabs | `src/app/configure.ts` |
| Quote for the chosen setup (round 2) | The Configure pane ends with "Request a quote for this setup"; the header and the part card say "Request a quote". All of them open the same request, which carries the product, the selected part, the configuration summary and code, and the view link | `src/app/configure.ts:60-66`, `src/app/quote.ts` |
| Quote on a phone (round 2) | At 720 px and below the quote button replaces the Help icon in the header and uses a short word; Help & about moves into the More group | `src/ui3.css` (`.quote-btn`, `#btn-help`), `scripts/smoke-ui.mjs` |
| Share with Embed (round 2) | One Share popover: copy link, Save PNG, Embed (the embed configurator, a lazy chunk), and a QR code (not on phones). An embed has no Share | `src/app/share.ts`, `src/app/embedConfig.ts` |
| Help & about (round 2) | One header button opens the help popover (a bottom sheet on a phone); About is its first item | `src/app/helpmenu.ts` |
| Part card (round 2) | Name, two lines and the quote button. Counted model facts and sourced real-machine figures sit under one "Technical details" disclosure that stays open or shut from card to card | `src/app/cards.ts:211-236`, `src/i18n2.ts` (`techDetails`) |
| Guided tour | One entry (`T`): the story chapter first, then each part; camera glide, explode amount and view mode per step; any drag pauses it and offers Resume | `src/tour.ts`, `src/app/story.ts`, `scripts/smoke-story.mjs` |
| Hotspots | Numbered dots, camera flies to the part and follows it when it explodes; previous/next, copy link | `src/hotspots.ts`, `src/app/cards.ts` |
| Configurator | Pump set: motor frame (5.5 / 7.5 / 11 kW), baseplate (open or skid), paint (blue, green, grey): 18 configurations. A choice swaps real glTF nodes live (`Rig.swapPart`), keeping camera, explode state and selection, and updates dimensions. State is the hash code `#cfg=`: each option contributes a letter and a choice code in option order, defaults omitted, e.g. `#cfg=m3b2f2` = 11 kW, skid, green. Unknown pairs are ignored. The paint is also exported as standard `KHR_materials_variants` | `src/app/configurator.ts`, `src/app/configure.ts`, `scripts/smoke-product2.mjs` |
| Quote request | A real `cta.href` is pre-filled: `mailto:` gets subject and body, an http link gets `product`, `part`, `view`, `config`, `cfg` query parameters. No backend, by design | `src/app/quote.ts` |
| Share | Link with the whole view in the hash, QR code (own encoder, no dependency), PNG at the canvas's device resolution on the studio gradient (transparent in a transparent embed) with the CC BY credit drawn in | `src/app/share.ts`, `src/app/qr.ts`, `src/app/snapshot.ts` |
| Dimensions | Engineering-style lines (extension lines, arrowheads, label at mid-span) in screen space. Each carries a figure and a `basis`: `real` needs an official source URL and the quoted passage (the validator accepts only listed domains); `model` states the model's nominal size. Fix at `98946e5`: the Dimensions button could show pressed with no lines on screen (the model exploded even by 1 %, for example after opening an information point). Now it shows pressed only while lines are drawn; a press closes the model with the normal Explode animation and then shows the lines; if no line fits the view, the camera eases back to the default framing; the M key also works while the Explode slider has focus. A random-click script ran about 690 actions over both products, at desktop and phone sizes, without a dead press. | `src/app/dimensions.ts`, `scripts/validate-product.mjs:197-215`, `scripts/smoke-dims.mjs` |
| AR | iOS: AR Quick Look with a real-length (4.5 m) and a 50 cm tabletop USDZ. Android: in-page WebXR (hit-test, DOM overlay, light estimation), the button appears only after `isSessionSupported('immersive-ar')` resolves true. Nothing AR-related loads before a tap | `src/app/ar.ts`, `src/app/xr.ts`, `scripts/build-ar.mjs`, `scripts/smoke-ar.mjs` |
| Embed | `?embed=1`: no title block, parts list, sheet, intro or hint, a compact icon bar, from 375x600 up. Parameters `lang`, `accent`, `env`, `airflow`, `view`, `tools`, `story`, `bg=transparent`, validated before they reach the DOM or CSS. The configurator produces the `<iframe>` snippet (with `allow="xr-spatial-tracking; fullscreen"`) | `src/app/embed.ts`, `src/app/embedConfig.ts`, `scripts/smoke-embed.mjs` |
| Scroll story | A second page, `story/`. The page scrolls natively and the scene eases toward the scroll position. Beats are authored per product kind in `src/story/arc.ts` (turbofan: whole, casing, apart, together, air, end; pump: whole, cut, apart, water, end; otherwise three beats). Panel text comes from `product.json` and the i18n tables, with short connecting lines in `src/story/text.ts` (EN, TR). Names and dots stay up while scrolling; the casing dissolves with the scroll (`17f860b`) | `story/index.html`, `src/story/main.ts`, `src/story/scene.ts`, `src/story/arc.ts` |
| Scroll story: no scroll-jacking | No `preventDefault` on wheel or touch; the viewer's orbit controls are disposed; the canvas is `touch-action: pan-y`; a sideways drag turns the machine up to 26 degrees and it springs back. The scene renders only while something changes, and not while off screen or in a hidden tab | `grep -rn preventDefault src/story`; `src/story/scene.ts`; `scripts/smoke-scroll.mjs` |
| Scroll story: reduced motion and no WebGL | With `prefers-reduced-motion` each panel is a still state: no easing, no fading with the scroll, no flow animation (4 checks). Without WebGL the poster stays, six text panels and both actions remain and there is no canvas | `src/story/main.ts`, `scripts/smoke-scroll.mjs` |
| Scroll story: posters | The opening frame per aspect (desktop, portrait, phone) and product is a pre-rendered poster; a check compares the live first frame with the settled view, so there is no jump after the model swap (88.7 % width on a 390 px phone) | `public/poster/story-*.webp`, `scripts/story-posters.mjs`, `scripts/smoke-scroll.mjs` |
| Scroll story: embed | The host page owns the scroll. A section of 600 vh holds a sticky iframe (`?embed=1&mode=scroll`) and a script of about 1 kB posts `{ type: 'showroom-scroll', progress }`. The iframe reads a message only if it comes from its parent window, has exactly that type, and carries a finite number in [0, 1]; nothing else in the message is read. The smoke test sends 15 invalid messages (wrong type, wrong shape, out of range, not a number) and all are rejected; a message from another window is ignored; no frames are drawn while the iframe is off screen | `src/story/embedSnippet.ts`, `src/story/messages.ts`, `story/embed-demo.html`, `scripts/smoke-scroll.mjs` |
| Language | EN and TR, the browser's language by default; numbers formatted per locale (`4.483 m` vs `4,483 m`) from data; every text field needs both languages or the build fails | `src/i18n.ts`, `src/i18n2.ts`, `src/format.ts`, `scripts/validate-product.mjs` |
| Phone | One dock row, a bottom sheet that peeks at about a third of the window and drags to full, hotspots hidden while one is selected, dots kept off the edges, 44 px-high controls, sans labels at 13 px or more | `src/ui2.css`, `src/ui3.css`, `src/sheet.ts`, `scripts/smoke-ui.mjs`, `scripts/smoke-layout.mjs` |
| Label fit | At 360, 390, 820 and 1280 px, in EN and TR: no clipped or ellipsised label text, no word broken across lines, a product title of at most two lines, no short label that wraps, no empty button, a readable credit line (also in the Factory) | `scripts/smoke-fit.mjs` |
| Accessibility | Parts-list rows are native buttons, hotspots show their name on hover and keyboard focus with a visible ring, Esc closes any panel, `prefers-reduced-motion` turns flights into cuts | `src/ui2.css`, `src/style.css` |
| Sales page | Bilingual page for machine makers; it imports no three.js and starts the real viewer in an iframe only when the visitor presses Launch | `overview/`, `scripts/smoke-landing.mjs` (10 checks) |

---

## 4. Quality operations

### 4.1 Test tiers

`./t fast` (target at most 60 s on a quiet machine; it can run longer on a loaded one):

1. `npx tsc --noEmit`
2. `npm run build`: `scripts/make-lite.mjs`, `scripts/validate-product.mjs` over every product, copy decoders, build, print sizes, enforce the 250 kB budget
3. `scripts/smoke.mjs` (viewer; it imports most of the other suites), `scripts/smoke-landing.mjs` (sales page), `scripts/smoke-product2.mjs` (second product), `scripts/smoke-switch.mjs` (product switch), `scripts/smoke-lite.mjs` (light model), `scripts/smoke-scroll.mjs` (scroll story)

`./t full` is `fast` plus `scripts/lighthouse.mjs`. The tiers exist so that nobody runs the slow suite after every small change: one `fast` after a whole package is built, one `full` per round or before a release.

### 4.2 Smoke suites

18 scripts match `scripts/smoke*.mjs`: `smoke` (orbit, explode, hotspots, tour, view modes, language, hash links, phone), `smoke-ui`, `smoke-layout`, `smoke-fit`, `smoke-content`, `smoke-scene`, `smoke-story`, `smoke-hangar`, `smoke-dims`, `smoke-embed`, `smoke-ar`, `smoke-polish`, `smoke-ideas`, `smoke-landing`, `smoke-product2`, `smoke-switch`, `smoke-lite`, `smoke-scroll`. Each check prints `ok` or `FAIL` with measured values, for example the 44 px touch-target check prints the sizes it measured.

Final results on `f217f2e` (Chromium with the GPU through ANGLE/Metal, macOS, Apple M5 Pro, 2026-12-19). Index and notes: [`docs/evidence/final/README.md`](evidence/final/README.md).

Later, on `86864ec` (2026-12-21, Windows, RTX 3060, headless Chromium), the fast tier ran 777 checks with 0 failed (smoke 587, landing 10, product2 60, switch 33, lite 22, scroll 65). On the header change (`aa62ae9`) the layout part passed 87/87, product2 60/60 and switch 33/33. Firefox and the full WebKit suite were not repeated on this commit.

| Suite | Result | Log |
|---|---:|---|
| `smoke.mjs` (includes the label-fit, UI, layout, hangar, embed, AR and story parts) | 553/553 | `docs/evidence/final/smoke.txt`, last line `smoke: 553/553 checks passed`; `grep -c FAIL` prints 0 |
| `smoke-landing.mjs` | 10/10 | `docs/evidence/final/landing.txt` |
| `smoke-scroll.mjs` | 64/64 (63/64 in the long run, see below) | `docs/evidence/final/scroll.txt` |
| `smoke-switch.mjs` | 33/33 | `docs/evidence/final/switch.txt` |
| `smoke-lite.mjs` | 22/22 | `docs/evidence/final/lite.txt` |
| `smoke-product2.mjs` | 60/60 | `docs/evidence/final/product2.txt` |
| `smoke.mjs` on Firefox | 307/307 | `docs/evidence/final/firefox.txt` |
| `smoke.mjs` on WebKit | 429/430 (the red is a Safari console warning, see below) | `docs/evidence/final/webkit.txt` |
| `smoke-scroll.mjs` on Firefox and WebKit | 64/64 each, last run at `53b6002` before the merge | no log kept |

Two reds in the final round, both kept in the logs:

- **Scroll story, Chromium.** In the long run one check was red: "each leader ends on a visible surface of the part it names (ray)", with `["fan","compressor_hp",null]` measured. The machine was loaded by other jobs at the time. Two repeats of the scroll suite right after it, on the same code, were 64/64. The logs of the repeats were not kept; `scroll.txt` is the red log.
- **WebKit.** 429/430. The red check is "no console errors or warnings": WebKit prints a warning that a preloaded font (Inter, Barlow Condensed, JetBrains Mono) was not used within a few seconds of the load event. It is a console warning about preload timing, not a functional failure.

Earlier rounds had reds, and they were kept: 366/368 at `4224e67`, 413/416 in the hangar round, 255/259 in an early lead run (logs kept in the owner's working notes, not in this repository). The reds noted then (`airflow.default`, two tablet title-line checks, an AR timeout) are green in the final run. A log of only greens is not evidence, which is why the earlier counts stay.

### 4.3 Three browser engines

The same suite runs in Chromium (with the GPU), Playwright Firefox (the engine of Zen) and Playwright WebKit (the engine of Safari): `BROWSER=firefox SMOKE_ONLY=desktop node scripts/smoke.mjs`, `BROWSER=webkit node scripts/smoke.mjs` (`scripts/smoke.mjs:93-95`; the pixel-measuring `ui` and `layout` parts are Chromium-only), and `SMOKE_BROWSER=firefox|webkit node scripts/smoke-scroll.mjs`. On `f217f2e` the main suite ran on Firefox (307/307) and WebKit (429/430); the scroll story on those two engines was last run at `53b6002`, before the merge. The earlier runs found real defects that Chromium hid, all fixed: a Firefox console warning about deprecated y-flip texture uploads (studio HDR now flipped once on the CPU, `src/stage.ts`) and Safari not returning focus to the button that opened a dialog (`src/ui.ts`), items 1 and 2 of the round 2 punch list (working notes, not in this repository).

### 4.4 Real devices

| Device | How driven | What was checked | Record |
|---|---|---|---|
| iPad Air 4, Chrome on iOS (WebKit) | WebDriverAgent over the network (`scripts/qa3-ipad.mjs`: shot, tap, swipe, pinch) | 2026-12-21, build `86864ec`: X-ray, cutaway, dimensions, Hangar, tour start, pump, Configure tab, orbit, Turkish; frame rates below. Earlier builds: portrait intro overlap, free-view framing, touch size, hangar, airflow, pinch, hotspot cards, AR chooser and Quick Look open and close | [`docs/evidence/final/README.md`](evidence/final/README.md); round 3 punch list for the earlier runs (working notes, not in this repository) |
| Samsung A32 (Mali-G52), Chrome 159, over USB | `adb` and CDP (`scripts/qa3-device.mjs`: load time, fps samples, console problems, layout lint) and real touches by adb | 2026-12-21, build `86864ec`: X-ray, cutaway, airflow, thrust setting, explode slider and reset, dimensions, all six tour steps, part cards, configurator to the quote note, share, Turkish, product switch both ways with the new header. No JavaScript errors in 12 scripted scenes. Earlier: in-page WebXR AR run | same |

**Frame rates, A32** (before `a89d8a7`, after `86864ec`): engine studio 25.7 to 26.2 fps, engine exploded 21.6 to 21.1, Hangar 19.9 to 20.7, Hangar X-ray with airflow 16.9 to 17.6, pump studio 39.5 to 40.5, Factory 33.2 to 35.5, engine story 22.3 to 22.8, pump story 38.5 to 44 (worst frame 322 to 83 ms). The longest stall in the engine story went from about 440 ms to about 111 ms with `392e8c4` (two repeats each).

**Frame rates, iPad Air 4**, four alternating runs per build, `a89d8a7` to `86864ec`: engine studio 33 to 34 fps became 53 to 56, exploding 25 to 36 became 49 to 57, Hangar 37 to 38 became 59, engine story 17 to 18 became 44 to 47, pump story 17 became 51 to 52. On `392e8c4`, one run: engine studio 53 to 54, explode 40, Hangar 58, pump 58 to 60, engine story 45, pump story 51. The cause was not drawing: it was ray tests against every triangle in JavaScript each frame. The fix is `src/blockRaycast.ts` (triangles grouped in runs of 32 with bounding boxes; the same hits as three.js on 3,600 rays) and silhouette maths without a call per point.

**Not covered.** The new header (product chips under the title, centred Studio / Hangar switch) was not tried on the real iPad, only at iPad sizes in Playwright WebKit and Chromium. The devices ran `86864ec`; `c9f0006` adds the story-outline, header, sideways-phone and language-fade changes, and `dc6ead6` adds the cold-start change on top and `98946e5` the two fixes (2, 3). Neither the real iPad nor the A32 has run `98946e5`, and the iPad has not run `dc6ead6`; the A32 opened both `c9f0006` and `dc6ead6` for the cold-start comparison in 1.10. Placing the AR model on a real floor has not been confirmed on a device, and the moved AR close button was seen and tapped in a real AR session on `68ee6b3`. These runs are not comparable with the emulated download profiles above. Older numbers: the A32 on `c1fa09c` read the first model at 2.5, 1.2 and 1.6 s on cold loads and the story scroll at 22 to 30 fps; the load time of 1.5 to 1.8 s is from an even earlier build.

**Known and unexplained.** Once, in a Chrome process on the A32 that had been open for a long time, reflections turned into black and white noise in every build; restarting Chrome removed it and it could not be reproduced (30 reloads, 14 tabs, screen sleep). Chrome on Android also shows its own "Translate page?" bar over the header for about 10 s when the phone and page languages differ.

Fixes that came out of the device runs: intro no longer overlaps the headline on portrait tablets (0 px overlap over 16 viewport and language combinations), engine width in free view on portrait iPad from about 40 % to about 59 %, all controls 44 px on coarse pointers, adaptive resolution on weak touch GPUs (reverts if it does not help). From the runs of 2026-12-21: a black model after the browser drops the graphics context of a background tab (the environment map is rebuilt on `webglcontextrestored`; verified on a desktop by forcing a lost context, not reproduced on the iPad after the fix, where a tab left two minutes in the background stayed fine), the tour legend hidden behind the tour card on phones, the sheet under the gesture bar after a product switch, a small tap area of the product name, and the AR close button hidden under Chrome's toolbar.

### 4.5 Measurement scripts

| Script | Measures |
|---|---|
| `scripts/speed-profile.mjs` | cold, warm and product-switch timelines under throttling, five profiles |
| `scripts/speed-soft.mjs` | click to the other product with the hidden copy, and when the copy is ready |
| `scripts/lighthouse.mjs` | Lighthouse mobile; `LH_RUNS`, `LH_DIST`, `LH_SOFTWARE`, `LH_JSON` switches |
| `scripts/lite-strip.mjs` | frame strip of the light-to-full swap |
| `scripts/load-profile.mjs` | phone on Slow 4G, 4x CPU: first paint and model drawn |
| `scripts/perf-frames.mjs` | mean frame cost with vsync off |
| `scripts/measure-hangar.mjs` | click to hangar visible under throttling |
| `scripts/measure-phone.mjs` | engine height as a share of the phone screen (23 % in v1; 38 % per the message of commit `1dbe353`) |
| `scripts/qa2-sweep.mjs` | layout lint over every control, EN and TR, three form factors: clipped text, off-screen boxes, tiny text, small targets, overflow, console errors, failed requests |

### 4.6 Critique rounds

Independent review by other AI models, given screenshots and a rubric and not the build history:

- **v1 critique, two models.** Ranked change lists that became the v2 plan. The README's list of changes names the commit for each; the review texts themselves are not published.
- **Factory critique, two models** (texts written in Turkish, kept in the owner's working notes, not in this repository). Both judged the first Factory a regression against Studio. Their points: the scale mannequin reads as plastic and steals the shot, the plinth is too light in X-ray and exploded views, a tank silhouette runs behind the headline, the pump is framed too small, edges clip on iPad and phone. Commit `7ee6ad4` answers the points about the mannequin, plinth and framing; `9c7a50f` brings back a scale figure as a lit, baked worker model. The Hangar now uses that same worker (commit `055ce85`), so the engine and the pump are shown against one figure.
- **QA sweeps.** `qa2` (101 screenshots, fixes listed with their commits) and `qa3` (real devices). Items left open are listed with their severity in the punchlists, not removed.

The critiques are opinions of other models on screenshots. They found real defects and directions; they are not proof of quality by themselves, which is why each finding is paired with a commit or a script.

### 4.7 Licence audit

Every shipped third-party asset is listed with author, licence and URL in `public/env/README.txt` and in the README credits: the turbofan (CC BY 4.0), the worker, used in both rooms (CC BY 4.0), Poly Haven props and HDRI (CC0), fonts (OFL). The pump and both rooms are original work. A search for a downloadable pump model with a commercial-use licence and separable parts found none usable (fused meshes, no licence, non-commercial, account or bulk-download gate), which is why the pump is generated in code.

### 4.8 How the work is run

The description is in the README section [How the work is run](../README.md#how-the-work-is-run). What backs each point: `git worktree list` and `git log --merges --oneline` for the parallel packages, the `t` script for the test tiers, the `scripts/*-sheet.mjs`, `*-shots.mjs` and `story-clip.mjs` scripts for the visual review, `docs/evidence/speed/` for the before and after measurements.

---

## Appendix: reference

The v1 reference sections (URL hash keys and keyboard shortcuts, the `product.json` field table, the configurator data format, AR build details, embed mode) are kept in [REFERENCE.md](REFERENCE.md). They were written for version 1 and extended for version 2; where this document and `REFERENCE.md` disagree on a number, this document and the code win.
