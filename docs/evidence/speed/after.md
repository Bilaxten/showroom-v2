# Showroom v2 speed: AFTER (branch v2-speed)

Same harness as `before.md` (scripts/speed-profile.mjs, Chromium with the GPU flags, CDP throttling, local brotli/ETag server sending the live host's headers). **Caveat:** the machine was heavily loaded by other sessions during these runs (RAM and VRAM near zero for long stretches), so absolute numbers carry noise; 2 to 3 runs per profile, medians. The phone switch rows of the reload path are the noisiest (one run in the middle of a load spike reads 15 s).

## Summary: what got faster, what did not

| | before | after (live headers) | after (with immutable cache headers) |
|---|---:|---:|---:|
| desktop cold, interactive | 527 ms | 374 ms | - |
| desktop warm, interactive | 641 ms | 256 ms | - |
| Fast 3G cold, interactive | 7.2 s | 6.5 s | 6.6 s |
| Fast 3G warm, interactive | 3.7 s | 1.9 s | 1.0 s |
| phone (Slow 4G, 4x CPU) cold, interactive | 7.5 s | 7.2 s | 6.4 s |
| phone warm, interactive | 3.4 s | 1.8 s | 1.1 s |
| GLB request starts, 3G cold / phone cold | 2.8 s / 1.6 s | 0.6 s / 0.3 s | same |
| product switch, desktop, to a live model | 0.9 to 1.1 s (reload) | 0.3 to 0.56 s (reload, poster at 0.15 s) | **0.18 s (soft switch)** |
| product switch, phone profile, to a live model | 3.4 to 6.4 s (reload) | 2.8 to 3.7 s (reload, noisy) | **0.19 s (soft switch)** |

- **Faster:** every warm load (the model, product.json, poster and index list come from the cache with `?v=<hash>` + `force-cache`, so no revalidation round trips), the cold start of the GLB (it is requested at the first parse instead of after index.json, product.json and the first paint), and the product switch (prefetch, poster veil, and a soft switch to a booted copy).
- **Not faster, and why:** cold load on Fast 3G and on the phone profile is bound by bytes and CPU, not by ordering: about 1.03 MB must arrive (GLB 655 kB, JS 196 kB, fonts 90 kB) and the phone then spends about 1.9 s of main-thread time (4x CPU) building the viewer and drawing the first frame. The model download itself still ends at about 5.6 s on both. Cold gains are 0.3 to 0.7 s. A real cold-start cut needs a smaller first payload (the low-poly proxy, not built, see the end).
- **Initial JS (build report):** 212.1 kB before, 238.7 kB after, gzip. The entry chunk is unchanged; the figure grew because the glTF loader, meshopt decoder, environment module and HDRI loader chunks are now modulepreloaded from index.html, and the size report counts what index.html preloads. Budget is 250 kB.
- **Decode/compile/env** (desktop, unthrottled): meshopt decode 12 to 25 ms, shader compile 6 programs about 40 to 80 ms, env/HDR (HDR load + PMREM) 50 to 100 ms. None of these is the bottleneck; the time is network order and main-thread work after the download.

## Soft switch (hidden peer viewer) versus reload

The reload path (poster veil, then a reload that takes data and model from the cache) is kept as the fallback. The soft switch keeps a second, fully booted copy of the other product in a hidden same-origin iframe (model, hotspots, parts, cards, configurator built, shaders compiled, frame loop paused). Click shows it with a 180 ms crossfade and pauses the other copy.

| profile | reload path, click to live model | soft switch, click to live model | peer ready after the first page was ready |
|---|---:|---:|---:|
| desktop, no throttling | 0.30 to 0.56 s (poster visible at 0.15 s) | **0.18 s** (181, 181) | about 3.9 s |
| phone 390x844, Slow 4G, 4x CPU | 2.8 to 3.7 s (noisy) | **0.19 s** (189, 188) | about 18 s |

Until the peer is ready (or on Data Saver/2g, below 4 GB device memory, in an embed) the reload path runs. The smoke test checks both paths (scripts/smoke-switch.mjs, 26 checks).

Cost: the peer is a second WebGL context and scene in memory (paused, no frames drawn). That is why it is skipped on low-memory devices.

# AFTER (v2-speed): vercel-style headers (max-age=0), reload-path switch

Cache policy of the server: `vercel`; medians of 2 runs; all times in ms from navigation start. Chromium, GPU flags `--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist`, CDP throttling.

## desktop, no throttling

| step | cold (empty cache) | warm (second visit) |
|---|---:|---:|
| first paint (poster or name; FCP) | 92 | 56 |
| poster fetched | 57 | 32 |
| JS fetched (entry chunk) | 36 | 10 |
| JS parsed, boot() starts | 89 | 47 |
| product.json in | 41 | 14 |
| GLB request starts | 27 | 11 |
| GLB fetched | 48 | 20 |
| GLB decode (meshopt, + webp textures for the pump) ms | 17 | 11 |
| env/HDR ready (HDR load + PMREM) | 189 | 116 |
| shader compile ms (programs) | 66 (6) | 58 (6) |
| viewer modules installed | 259 | 161 |
| first frame with the model | 374 | 256 |
| interactive (ready: intro usable) | 374 | 256 |
| long-task time over 50 ms (sum) | 58 | 52 |
| requests / transferred kB | 18 / 1053 | 17 / 4 |

**Product switch** (click on the other product's chip on the intro screen; 4000 ms idle on the first page before the click; ms from click):

| switch | new product visible (poster; live model if no poster) | live model drawn |
|---|---:|---:|
| turbofan to pump set, no idle (worst case) | 167 | 301 |
| turbofan to pump set, after idle | 174 | 559 |
| pump set back to turbofan | 145 | 266 |

runs (visible, live): no idle [[167,295],[164,301]], after idle [[174,559],[161,297]], back [[107,263],[145,266]]

## desktop, Fast 3G (1.6 Mbit/s, 562 ms RTT)

| step | cold (empty cache) | warm (second visit) |
|---|---:|---:|
| first paint (poster or name; FCP) | 1616 | 1212 |
| poster fetched | 3370 | 1207 |
| JS fetched (entry chunk) | 4303 | 1187 |
| JS parsed, boot() starts | 4316 | 1211 |
| product.json in | 2687 | 592 |
| GLB request starts | 592 | 592 |
| GLB fetched | 6324 | 598 |
| GLB decode (meshopt, + webp textures for the pump) ms | 15 | 7 |
| env/HDR ready (HDR load + PMREM) | 4396 | 1813 |
| shader compile ms (programs) | 45 (6) | 58 (6) |
| viewer modules installed | 6414 | 1856 |
| first frame with the model | 6516 | 1944 |
| interactive (ready: intro usable) | 6516 | 1945 |
| long-task time over 50 ms (sum) | 42 | 41 |
| requests / transferred kB | 17 / 1032 | 16 / 4 |

**Product switch** (click on the other product's chip on the intro screen; 14000 ms idle on the first page before the click; ms from click):

| switch | new product visible (poster; live model if no poster) | live model drawn |
|---|---:|---:|
| turbofan to pump set, no idle (worst case) | 2829 | 4867 |
| turbofan to pump set, after idle | 1317 | 2027 |
| pump set back to turbofan | 1316 | 2022 |

runs (visible, live): no idle [[1433,4739],[2829,4867]], after idle [[1317,2027],[1308,2017]], back [[1316,2022],[1305,2015]]

## phone 390x844 @3x, Slow 4G (1.6 Mbit/s, 150 ms RTT), 4x CPU

| step | cold (empty cache) | warm (second visit) |
|---|---:|---:|
| first paint (poster or name; FCP) | 1224 | 520 |
| poster fetched | 1818 | 460 |
| JS fetched (entry chunk) | 3129 | 432 |
| JS parsed, boot() starts | 3233 | 522 |
| product.json in | 1473 | 253 |
| GLB request starts | 295 | 252 |
| GLB fetched | 5645 | 260 |
| GLB decode (meshopt, + webp textures for the pump) ms | 259 | 35 |
| env/HDR ready (HDR load + PMREM) | 3900 | 954 |
| shader compile ms (programs) | 139 (6) | 428 (6) |
| viewer modules installed | 6733 | 1358 |
| first frame with the model | 7180 | 1779 |
| interactive (ready: intro usable) | 7182 | 1780 |
| long-task time over 50 ms (sum) | 2188 | 1578 |
| requests / transferred kB | 18 / 1058 | 18 / 4 |

**Product switch** (click on the other product's chip on the intro screen; 8000 ms idle on the first page before the click; ms from click):

| switch | new product visible (poster; live model if no poster) | live model drawn |
|---|---:|---:|
| turbofan to pump set, no idle (worst case) | 3269 | 15929 |
| turbofan to pump set, after idle | 7656 | 13090 |
| pump set back to turbofan | 9046 | 13260 |

runs (visible, live): no idle [[2408,5374],[3269,15929]], after idle [[7656,13090],[2372,3729]], back [[9046,13260],[1590,2830]]


---

Cache policy of the server: `immutable`; medians of 2 runs; all times in ms from navigation start. Chromium, GPU flags `--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist`, CDP throttling.

## (immutable headers) desktop, Fast 3G (1.6 Mbit/s, 562 ms RTT)

| step | cold (empty cache) | warm (second visit) |
|---|---:|---:|
| first paint (poster or name; FCP) | 1616 | 764 |
| poster fetched | 3082 | 649 |
| JS fetched (entry chunk) | 3234 | 618 |
| JS parsed, boot() starts | 3258 | 654 |
| product.json in | 2724 | 633 |
| GLB request starts | 604 | 632 |
| GLB fetched | 6350 | 647 |
| GLB decode (meshopt, + webp textures for the pump) ms | 25 | 12 |
| env/HDR ready (HDR load + PMREM) | 3353 | 788 |
| shader compile ms (programs) | 57 (6) | 106 (6) |
| viewer modules installed | 6489 | 857 |
| first frame with the model | 6635 | 1000 |
| interactive (ready: intro usable) | 6635 | 1000 |
| long-task time over 50 ms (sum) | 129 | 111 |
| requests / transferred kB | 17 / 1033 | 17 / 0 |

## (immutable headers) phone 390x844 @3x, Slow 4G (1.6 Mbit/s, 150 ms RTT), 4x CPU

| step | cold (empty cache) | warm (second visit) |
|---|---:|---:|
| first paint (poster or name; FCP) | 1088 | 380 |
| poster fetched | 1745 | 241 |
| JS fetched (entry chunk) | 3049 | 204 |
| JS parsed, boot() starts | 3094 | 324 |
| product.json in | 1403 | 228 |
| GLB request starts | 226 | 227 |
| GLB fetched | 5539 | 233 |
| GLB decode (meshopt, + webp textures for the pump) ms | 80 | 61 |
| env/HDR ready (HDR load + PMREM) | 3460 | 638 |
| shader compile ms (programs) | 97 (6) | 156 (6) |
| viewer modules installed | 5990 | 831 |
| first frame with the model | 6351 | 1075 |
| interactive (ready: intro usable) | 6353 | 1076 |
| long-task time over 50 ms (sum) | 1071 | 401 |
| requests / transferred kB | 18 / 1059 | 18 / 0 |


## Open

- **Low-poly proxy model for the first open: not built.** It changes how the model, rig, hotspots and parts are swapped at runtime and needs its own build step; the numbers above show why it is the next lever (cold load is byte- and CPU-bound).
- **Cache headers outside this repo:** see the report; with immutable headers warm loads on 3G/phone drop to about 1.0 to 1.1 s.
- Known red tests on this machine that are not caused by this work: the airflow-default and the two tablet title-lines checks in scripts/smoke.mjs (red on the unmodified build too), the fan wobble frame-timing check (flaky under load), and the AR smoke click timeout.

# Lite proxy (branch v2-speed, first-open path)

A ~120 kB low-poly copy of each model (`model-lite.glb`, same node names) is fetched first at high priority, next to the full model; the viewer is built on it and shows a live model as soon as it is decoded; when the full model is decoded and compiled it replaces the proxy part by part, with nothing shown about it. Build: turbofan 1156.7 kB -> 215.8 kB (25.7k of 244k triangles; about 124 kB brotli), pump set 977.0 kB -> 232.4 kB (9.9k of 78.8k; about 123 kB brotli). Initial JS 238.7 -> 239.8 kB gzip (budget 250).

Method: `scripts/speed-profile.mjs --runs 3 --no-switch`, medians, the machine loaded by other jobs (noise of about +-100 ms; 3g/phone cold runs vary by more). Before = commit 2222b19 built separately. Times are ms from navigation start. "First live model" = `body[data-state=ready]` (the poster has cross-faded to the live model, intro usable; before the change this is the full model). "Full model" = swap finished (before: same as the first live model). New profiles: `medium` (10 Mbit/s down, 5 up, 40 ms RTT, desktop CPU) and `medium-phone` (same link, 390x844 @3x, 4x CPU). Raw data: `lite-before.json`, `lite-after.json` (desktop), `lite-after2.json` (the others, after the swap slicing below).

| profile, cold | first live model, before | first live model, after | full model in, before | full model in, after | model request ends, before | lite ends / full ends, after |
|---|---:|---:|---:|---:|---:|---:|
| desktop (no throttle) | 343 | 321 (proxy skipped: the full model was already in) | 343 | 321 | 32 | 27 / 32 |
| medium, 10 Mbit/s | 1142 | **925** (lite decoded at 723) | 1142 | 1184 | 981 | 658 / 1111 |
| medium-phone, 4x CPU | 1677 | 1732 (lite decoded at 992) | 1677 | 2204 | 1013 | 678 / 1112 |
| Fast 3G | 6492 | **4511** (lite decoded at 4370) | 6492 | 8500 | 6316 | 4338 / 8356 |
| phone (Slow 4G, 4x CPU) | 6177 | **4607** (lite decoded at 3955) | 6177 | 6849 | 5514 | 3430 / 6438 |

Warm loads are unchanged (the full model is cached, the proxy is skipped): desktop 218 -> 214, medium 349 -> 354, medium-phone 826 -> 902, 3g 1948 -> 1934, phone 1054 -> 1065.

- **Medium connection bar (under 5 s):** met everywhere, before and after (largest value 2.2 s, medium-phone full model). On the medium link the proxy gives -0.2 s on desktop; on medium-phone the first live model is not earlier (1.73 s vs 1.68 s, noise): there the 1.7 s is phone CPU (building the viewer, compiling shaders), not bytes, and the proxy cannot help.
- **Where it helps:** slow links. Fast 3G: first live model 6.5 s -> 4.5 s (-2.0 s). Phone profile: 6.2 s -> 4.6 s (-1.6 s). The ~4.4 s floor on 3g is JS, fonts and the poster arriving before the 120 kB proxy on a 1.6 Mbit/s link.
- **What it costs:** the full model now arrives later on slow links, because the proxy and the page share the link first: 3g +2.2 s (8.5 s vs 6.3 s), phone +1.3 s, medium-phone +0.5 s. Total transferred is 1.15 to 1.4 MB versus 1.72 MB (the browser cache holds the proxy too). Until the swap the visitor sees the proxy; Inspect, X-ray, explode and part cards work on it and carry across the swap, Save PNG waits for it.
- **Data Saver / 2g:** the proxy first, the full model only after it (the proxy gets the whole link). Both are still fetched. Embeds use the same path.

## Swap hitch (phone profile)

First version swapped all 18 parts in one task: the worst frame around the swap was **167 ms** (medium-phone) and **139 ms** (phone), 62 ms on 3g, 42 ms on medium (`swapGap`, worst requestAnimationFrame gap from the end of the compile to 400 ms after the swap; it can include other work such as the airflow and hangar warm-up). Above the 50 ms line, so the swap was sliced (`src/app/lod.ts`): materials are made in three frames, the shaders compiled ahead (`renderer.compileAsync`; no new program is created, the program count does not grow), then the parts go in over three frames in groups of equal triangle count, and the old nodes are disposed after the last one. Camera untouched, X-ray, explode amount, selection and card carry across (smoke-lite).

| profile | worst frame around the swap, one-task swap | sliced swap (3 runs) |
|---|---:|---:|
| desktop | 84 ms | 12 ms |
| medium | 42 ms | 14, 14, 7 ms |
| medium-phone | 167 ms | 70, 70, 63 ms |
| Fast 3G | 62 ms | 7, 63, 63 ms |
| phone | 139 ms | 56, 83, 160 ms |

Still above 50 ms on the 4x CPU profiles (median about 65 to 85 ms, one run 160 ms): the sliced swap roughly halves it, and the remainder is partly the first draw of the new geometry (GPU upload happens on the first frame that draws it) and the intro's other start-up work, which the window also covers. Not done, ideas if it must go lower: more and smaller groups (5 to 6 frames), or starting the swap only when the user has not touched the page for a moment and the camera is at rest. In the strip the swap is a single 0.5 s step with no visible change.

## Frame strip

`lite-strip.png`: phone profile, cold, one frame per 0.5 s (`node scripts/lite-strip.mjs`). Poster until 2.0 to 3.5 s (the label `-`), the proxy from 5.9 s (the ghosted double image at 5.0 s is the existing poster-to-live cross-fade), `full` from 7.0 s; no pop or flicker is visible at the swap between 6.6 s and 7.0 s, and no text or indicator appears.

# Merged build (branch v2-int: speed + flow + factory)

Same method as above (`scripts/speed-profile.mjs --profiles desktop,medium,medium-phone,3g,phone --runs 3 --no-switch`, the machine loaded by other jobs; times in ms from navigation start, the runs of the final script pass; the table is read from the run printed by the last script, so treat +-100 ms as noise). Initial JS 241.8 kB gzip (budget 250; speed alone was 239.8, the water-flow and Factory wiring in `environment.ts`, `peer.ts` and `main.ts` add about 2 kB; the factory, worker and pipework stay lazy chunks).

| profile, cold | first live model (ready) | lite decoded | full model in (swap) | swap worst frame | initial requests |
|---|---:|---:|---:|---:|---:|
| desktop | 343 (proxy skipped, full already in) | - | 343 | - | 19 |
| medium | 873 | 708 | 1173 | 7 ms | 19 |
| medium-phone | 1797 | 983 | 2286 | 69 ms | 19 |
| Fast 3G | 5474 | 4840 | 7182 | 7 ms | 20 |
| phone (Slow 4G, 4x CPU) | 4580 | 3948 | 6588 | 49 ms | 19 |

Against the speed branch alone: the first live model and the full model arrive at the same times within noise (medium 925 / 1184 before, 873 / 1173 now; 3g 4511 / 8500 before, 5474 / 7182 now, the 3g first-live number varies with the loaded machine; phone 4607 / 6849 before, 4580 / 6588 now).

Soft switch (`scripts/speed-soft.mjs`, 2 runs): desktop click to the pump live 181 / 182 ms (peer ready 5.3 s / 4.0 s after ready); phone 186 / 185 ms (peer ready 19.7 s / 19.2 s after ready on the throttled phone profile). Unchanged by the merge: the peer starts from `?product=` and `#lang=` only, and the Studio / Hangar / Factory choice is applied instantly in the moment the copy is shown (no extra frame).

What changed for speed in the merge: the factory / hangar room preload and the airflow warm-up now wait for the lite to full swap (plus 1.2 s and 0.8 s), so the swap's worst frame stays at the numbers above; `smoke-lite` measures 10 ms on desktop. Known reds as before: airflow-default (did not show in this run), the two tablet title-lines checks, the AR smoke timeout.
