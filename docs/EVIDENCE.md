# Evidence

The one place for build hashes, dated test rounds and the numbers that belong to a single build. Other documents link here instead of repeating a count. Where a log was kept it is in [`evidence/final/`](evidence/final/README.md) or [`evidence/speed/`](evidence/speed/); where it was not kept, the line says so.

- The hashes below are commits of the private working repository, not of this one. This repository holds published snapshots (section 2).
- "kB" is 1,024 bytes, as the build prints it.
- The published build is `9a251c4` (2026-12-22). It differs from `d3a3766` only in the load times shown on the pages, two pictures of the sales page and the scripts for them, so the results of `d3a3766` stand for it: section 3.8 has its test round, section 3.9 its load times. Sections 3.1 to 3.7 describe older builds and are kept as history; their numbers do not describe the published one.

## 1. Builds, in order

Commit dates are those of the working repository.

| Build | Date | What it is |
|---|---|---|
| `cd1dcbe` | 2026-12-18 | The previously published version. Baseline of every before and after in `evidence/speed/` |
| `54afdf9` | 2026-12-18 | The pump set added as the second product |
| `53b6002` | 2026-12-19 | Load-order change. Merged the branches `v2-speed`, `v2-flow`, `v2-factory`, `v2-ui2` and `v2-story`. Source of the download-speed measurements ("speed run") |
| `c1fa09c` | 2026-12-19 | Scroll story reads the window size once per box. Lighthouse comparison baseline for `f217f2e` |
| `f217f2e` | 2026-12-19 | A second visit starts on the cached full model. The macOS round (3.3) |
| `a89d8a7` | 2026-12-19 | `f217f2e` plus a fix of the pump casing model, its water path and its poster images |
| `86864ec` | 2026-12-21 | Merge of the phone fixes into the iPad speed work: ray tests only near the ray, environment map rebuilt after a lost graphics context, four fixes found on real devices. Fast tier (3.5) and real-device round (3.6) |
| `392e8c4` | 2026-12-21 | Story outlines built one at a time after loading |
| `aa62ae9` | 2026-12-21 | New header: product chips under the title, centred Studio / Hangar switch |
| `68ee6b3` | 2026-12-21 | Phone held sideways: panel arrow stays inside its frame. The AR close button was seen in a real AR session on it |
| `c9f0006` | 2026-12-21 | Language fade: the room build waits until the texts have faded |
| `dc6ead6` | 2026-12-21 | Cold start: shader programs linked in parallel, room textures painted in a worker |
| `98946e5` | 2026-12-21 | `dc6ead6` plus the section-cut and Dimensions-button fixes, plus a smoke-test fix (the loading still holds the light model back too). The code of the published snapshot `f68d296` |
| `360bb47` | 2026-12-22 | The large revision: turbofan rebuilt from code, new surfaces and light, Hangar and Factory reworked, light tier for weak phone GPUs, simpler interface. Full test round (3.8) |
| `d3a3766` | 2026-12-22 | Load order: the small model comes first on every visit; one shader per frame where compiling would block the page (3.9) |
| `9a251c4` | 2026-12-22 | Sales page and About: load times measured on real devices, the QR code in the share picture carries the public address. The published build and the code of this snapshot |

Other commits named in the documents: `d868525` (2026-12-19, light model first), `17f860b` (2026-12-19, scroll-driven casing dissolve), `4224e67` (2026-12-17, merge of the layout branch; a test round with reds, 3.1), `1dbe353` (2026-12-16, phone portrait framing, engine 23 % to 38 % of the screen height), `7ee6ad4` and `9c7a50f` (2026-12-18, Factory plinth and framing; real worker figure), `055ce85` (2026-12-19, the Hangar uses the same worker).

## 2. Published snapshots (this repository)

| Commit | Date | Code of |
|---|---|---|
| `45151da` | 2026-12-19 | First snapshot, "Showroom v2: interactive 3D product showcase" |
| `69fbd9f` | 2026-12-21 | `68ee6b3` |
| `3b2efab` | 2026-12-21 | Documents only: final test results, AR close button |
| `91b66f0` | 2026-12-21 | `c9f0006` |
| `2075193` | 2026-12-21 | `dc6ead6` |
| `f68d296` | 2026-12-21 | `98946e5` |
| this one | 2026-12-22 | `9a251c4` |

The history of this repository is these snapshots. The working history (including the merge commits of the parallel packages) is private.

## 3. Test rounds, in order

All "Windows" runs: RTX 3060, headless Chromium, `t fast` or the suites named. All "macOS" runs: Apple M5 Pro, headless Chromium (GPU through ANGLE/Metal), Playwright Firefox, Playwright WebKit.

### 3.1 Earlier rounds, kept because they had reds

366/368 on `4224e67`, 413/416 in the hangar round and 255/259 in an early lead run. Their logs stay in the owner's working notes. The reds then (`airflow.default`, two tablet title-line checks, an AR timeout) are green in the final run. A log of only greens is not evidence, which is why these counts stay.

### 3.2 Download speed, the speed run

Build `53b6002` (commit of 2026-12-19; the day of the measurement is not recorded), Windows PC, emulated profiles. Method, profiles and result tables: [ENGINEERING.md 1.1 and 1.2](ENGINEERING.md#1-speed). Log: `evidence/final/speed.txt`; the published version measured the same way: `evidence/speed/before.md`. The run was not repeated on any later build. Later commits changed the load path in small ways (rounded nacelle shell, second visit on the cached full model, rooms built in steps, cold start). The one comparison made on the later machine is Lighthouse (3.3).

### 3.3 `f217f2e`, 2026-12-19, macOS

| Suite | Result | Log |
|---|---:|---|
| `scripts/smoke.mjs`, Chromium | 553/553 | `smoke.txt` |
| `scripts/smoke-landing.mjs` (sales page) | 10/10 | `landing.txt` |
| `scripts/smoke-product2.mjs` (second product) | 60/60 | `product2.txt` |
| `scripts/smoke-switch.mjs` (product switch) | 33/33 | `switch.txt` |
| `scripts/smoke-lite.mjs` (light model) | 22/22 | `lite.txt` |
| `scripts/smoke-scroll.mjs` (scroll story), Chromium | 63/64 in the logged run; 64/64 in two repeats right after (logs not kept) | `scroll.txt` |
| `smoke.mjs` on Firefox | 307/307 | `firefox.txt` |
| `smoke.mjs` on WebKit | 429/430 | `webkit.txt` |
| Lighthouse mobile, simulated Slow 4G, local, median of 3 | performance 89, LCP 3.65 s, TTI 5.22 s, FCP 0.90 s, TBT 75 ms, 1818 kB in 25 requests | `lighthouse.txt` |
| Initial JavaScript | 245.7 kB gzip of 250 | `build.txt` |

Logs are in `evidence/final/`, as printed; only the contact address of the sales page is replaced by `<contact address>` in `landing.txt`. `lighthouse.txt` is written by hand from the three printed run lines. The scroll story on Firefox and WebKit was last run on `53b6002` (64/64 each, no log kept).

Lighthouse on `c1fa09c`, same way, same machine: 89, LCP 3.65 s, so the later changes did not move it. Other Lighthouse scores in earlier notes (78 on `53b6002`, 76 to 80 for the previously published version) come from another PC and are not comparable. A first run in a fresh browser scores lower; a single run on a loaded machine read 54 and is not counted.

**The two reds.**

- `scroll.txt`: "each leader ends on a visible surface of the part it names (ray)", measured `["fan","compressor_hp",null]`. Other jobs loaded the machine. Two repeats of the suite right after, on the same code, passed 64/64. The red log is kept instead of a clean one.
- `webkit.txt`: "no console errors or warnings". The message is Safari's warning that a preloaded font (Inter, Barlow Condensed, JetBrains Mono) was not used within a few seconds of the load event. It is a console warning about preload timing; the other 429 checks pass.

### 3.4 `a89d8a7`, 2026-12-19, macOS

The change touches only the pump casing model, its water path and its poster images. Repeated on it in Chromium, logs not kept: second product 60/60, light model 22/22, product switch 33/33, scroll story 64/64, `SMOKE_ONLY=ui,content,story` of the main suite 115/115. The full main suite, Firefox, WebKit and Lighthouse were not repeated.

`SMOKE_ONLY=desktop,scene,ideas,polish` gave 187/193 while macOS ran a media scan. The six reds: fan speed settling, the section slider back at 0, the step from the story into the tour, the share sheet on a phone, closing an isolated part, and the length of camera moves. Three of them (share sheet, isolated part, camera moves) stayed red in a second run, and the same suite on `f217f2e` under the same load gave the same three reds. `f217f2e` had passed all of them earlier that day. They were not repeated on `a89d8a7` without the load.

### 3.5 2026-12-21, Windows

Builds in the order of the history (section 1).

| Build | What was run | Result |
|---|---|---|
| `86864ec` | `t fast` | 777 checks, 0 failed (smoke 587, landing 10, product2 60, switch 33, lite 22, scroll 65) |
| `aa62ae9` | interface and polish parts; scroll story; light model; sales page; label fit | 83/83; 65/65; 22/22; 10/10; no finding |
| `aa62ae9` | layout part, second product, product switch | 87/87, 60/60, 33/33 |
| `68ee6b3` | layout part | 87/87 (also recorded for `aa62ae9`); desktop part 180/181, see below |
| `c9f0006` | desktop part (run twice); scene, hangar and polish parts; second product; product switch | 181/181; 96/96; 60/60; 33/33 |
| `dc6ead6` | full main suite: desktop, tour, mobile 232; scene, hangar, polish, airflow, AR, embed 200; content, ideas, story 70; interface, layout, fit, dimensions 169 | 671/671, plus sales page 10/10, second product 60/60, product switch 33/33, light model 22/22, scroll story 64/64 |
| `98946e5` | full main suite: 232, 202, 70, 176 as above | 680/680, plus sales page 10/10, second product 60/60, product switch 33/33, light model 22/22, scroll story 64/64 |

The rest of the main suite was last run in full on `86864ec` before `dc6ead6`. Firefox and WebKit full suites were not repeated on any of these builds.

Reds and fixes in this round:

- `68ee6b3`, desktop part 180/181: the language fade on the intro screen could jump instead of fading. The room of the current product is built in the background a few seconds after opening and its longest step held the page for about 200 ms; when that met the fade, the text jumped. `c9f0006` waits until the fade is over. Longest pause inside the fade, six loads each in a fresh browser: 37 to 211 ms before, 28 to 36 ms after. An earlier note blamed the hidden copy of the other product; that was wrong.
- `98946e5`: one check (the loading still) failed once in the first run because the test held back only the full model, not the light one. The test was corrected and passed.

Live site, `dc6ead6` and `98946e5`: opened in Chromium, Firefox and WebKit with both rooms and the language switch, and the section cut and Dimensions button tried on both products, without errors.

**Section cut (`98946e5`).** Checked at 12 cut values on both products, plus X-ray and Cutaway, five cameras, explode 0 and 50, the rooms and the light model. A new smoke check renders the cut twice with a tiny camera nudge: the old build scores 2.4 to 3.9 on the difference, the new one 0.02. What changed: [ENGINEERING.md 2](ENGINEERING.md#2-visual-quality).

**Dimensions button (`98946e5`).** A random-click script ran about 690 actions over both products at desktop and phone sizes without a dead press. What changed: [ENGINEERING.md 3](ENGINEERING.md#3-customer-feel-and-sales-ux).

### 3.6 Real devices, build `86864ec`, 2026-12-21

Samsung A32 (Mali-G52, Chrome 159, over USB, real touches by adb; `scripts/qa3-device.mjs`) and iPad Air 4 (Chrome on iOS, which is WebKit; touches by WebDriverAgent; `scripts/qa3-ipad.mjs`).

A32, touch-checked: X-ray, cutaway, airflow, thrust setting, explode slider and reset, dimensions, all six tour steps, part cards, configurator to the quote note, share, Turkish, product switch both ways. No JavaScript errors in 12 scripted scenes. Frame rate before (`a89d8a7`) and after (`86864ec`):

| Scene | fps before | fps after |
|---|---:|---:|
| Engine, studio | 25.7 | 26.2 |
| Engine, exploded | 21.6 | 21.1 |
| Hangar | 19.9 | 20.7 |
| Hangar, X-ray with airflow | 16.9 | 17.6 |
| Pump, studio | 39.5 | 40.5 |
| Factory | 33.2 | 35.5 |
| Engine story | 22.3 | 22.8 |
| Pump story | 38.5 | 44 (worst frame 322 to 83 ms) |

The longest stall in the engine story went from about 440 ms to about 111 ms with `392e8c4` (two repeats each).

iPad Air 4, four alternating runs per build, `a89d8a7` to `86864ec`:

| Scene | fps before | fps after |
|---|---:|---:|
| Engine, studio | 33 to 34 | 53 to 56 |
| Engine, exploding | 25 to 36 | 49 to 57 |
| Hangar | 37 to 38 | 59 |
| Engine story | 17 to 18 | 44 to 47 |
| Pump story | 17 | 51 to 52 |

On `392e8c4`, one run: engine studio 53 to 54, explode 40, Hangar 58, pump 58 to 60, engine story 45, pump story 51. The cause was ray tests against every triangle in JavaScript on each frame, not drawing. The fix, `src/blockRaycast.ts`, groups triangles in runs of 32 with bounding boxes and gives the same hits as three.js on 3,600 rays, plus silhouette maths without a call per point. Touch-checked on the iPad: X-ray, cutaway, dimensions, Hangar, tour start, pump, Configure tab, orbit, Turkish.

**Fixed because of these runs.** A black model after the browser drops the graphics context of a background tab (the environment map is rebuilt on `webglcontextrestored`; verified on a desktop by forcing a lost context, and on the iPad a tab left two minutes in the background stayed fine). The tour legend hidden behind the tour card on phones. The sheet under the gesture bar after a product switch. The small tap area of the product name. The AR close button hidden under Chrome's toolbar.

**AR.** On the A32 (`a89d8a7`) the WebXR session starts, the camera works, the hint shows and closing returns to the page. The moved close button was seen and tapped in a real AR session on `68ee6b3`. iPad Safari opened and closed AR Quick Look on an earlier build. Placing the model on a real floor has not been confirmed. AR inside a cross-origin iframe and the Android Scene Viewer path are not verified (the Scene Viewer intent was removed after it closed on its own on the test phone).

**Not run on a real device.** The header of `aa62ae9` (product chips under the title, centred Studio / Hangar switch) on the iPad: it was tried only at iPad sizes in Playwright WebKit and Chromium. Neither device had run `98946e5` when this round was written; the iPad had not run `dc6ead6` either. The A32 opened `c9f0006` and `dc6ead6` for the cold-start comparison only (3.7). What came after `86864ec` and was not run on the devices: the story outlines, the header, the sideways-phone fix and the language-fade fix.

**Older device runs.** The A32 on `c1fa09c`: first model at 2.5, 1.2 and 1.6 s on cold loads, story scroll at 22 to 30 fps; a load time of 1.5 to 1.8 s is from an even earlier build. The iPad ran earlier builds: portrait intro overlap, free-view framing, touch size, hangar, airflow, pinch, hotspot cards, AR chooser and Quick Look open and close.

**Known, unexplained.** Once, in a Chrome process on the A32 that had been open for a long time, reflections turned into black and white noise in every build. Restarting Chrome removed it and it could not be reproduced (30 reloads, 14 tabs, screen sleep).

### 3.7 Cold start, `c9f0006` against the first build with the worker, then `dc6ead6`

What changed and why: [ENGINEERING.md 1.10](ENGINEERING.md#110-cold-start-parallel-program-links-room-textures-in-a-worker).

Windows PC, headless Chromium, cold cache, local server, 2 runs each:

| Measure | Product | `c9f0006` | with the worker |
|---|---|---|---|
| Time to ready, normal CPU | engine | 1.79 / 1.82 s | 1.25 / 1.33 s |
| Time to ready, normal CPU | pump | 3.43 / 2.75 s | 1.65 / 1.63 s |
| Longest frame gap after ready, normal CPU | engine | 188 / 229 ms | 90 / 97 ms |
| Longest frame gap after ready, normal CPU | pump | 285 / 257 ms | 0 / 63 ms |
| Longest frame gap after ready, 4x CPU slowdown | engine | 243 / 201 ms | 118 / 111 ms |
| Longest frame gap after ready, 4x CPU slowdown | pump | 285 / 292 ms | 90 / 90 ms |

0 means no gap above the 50 ms threshold.

Samsung A32 (page served from the PC over USB, download cache off, the phone's shader cache not cleared), 3 runs each, the build published then against `c9f0006`: longest gap while opening, engine 567 to 666 ms before and 300 to 417 ms after, pump 750 to 1150 ms before and 283 to 684 ms after. After opening, the engine's gaps are about the same (150 to 183 ms before, 117 to 250 ms after). The Hangar is ready after about 12 s on both builds.

Picture: Hangar and Factory compared with `c9f0006`, no visible change (mean pixel difference 0.52 and 0.10 of 255; the differing pixels are moving edges and hotspot markers).

### 3.8 `360bb47` and `d3a3766`, 2026-12-22, Windows

Full round on `360bb47`, headless Chromium on the RTX 3060. Logs not kept in this repository.

| Suite | Result |
|---|---:|
| Main suite, desktop part | 220/221 |
| Main suite, layout and label fit | 95/95 |
| Main suite, tour, mobile, story, airflow, use | 120/121 |
| Main suite, behaviour, content, ideas, polish, interface, AR, dimensions, embed | 251/251 |
| Main suite, scene and hangar | 81/81 |
| Sales page | 10/10 |
| Second product | 60/60 |
| Product switch | 35/35 |
| Light model | 22/22 |
| Light tier for weak phone GPUs | 15/15 |
| Scroll story | 64/64 |
| Every part card of both products (`scripts/smoke-cards.mjs`) | 105/105 |
| **All** | **1,078/1,080** |

The two reds were a cross-fade on the intro screen and the fade of the housing in the tour (377 ms, limit 330). Other jobs loaded the PC at the time; both passed when repeated alone.

`d3a3766` changes only `src/loader.ts` and `src/app/lod.ts`, so only the suites that touch loading and the model swap were repeated on it: light model 26/26 (four new checks: a fast link, with the model turned by hand and a part card open while the full model arrives), light tier 15/15, product switch 35/35, second product 60/60, scroll story 65/65, and the ideas, embed and content parts of the main suite 73/73. In the first run two checks were red and both faults were in the tests: a camera limit that did not allow for the opening camera move, and a wait that took the page's own address clean-up for the product switch. After the correction the light model passed twice and the second product three times.

Not repeated on these builds: the full suites in Firefox and WebKit, and Lighthouse.

### 3.9 Load order, `360bb47` against `d3a3766`, 2026-12-22

On a fast connection the small and the full model arrive almost together. The page then took the visit for a cached one, skipped the small model and showed nothing until the full one was read and its shaders compiled. Now the small model always comes first.

Windows PC, both builds from the same local server, turbofan, headless, a fresh profile for each cold open, builds alternated. Median, with the lowest and highest value in brackets. 10 cold and 5 warm opens per build.

| Time to the first 3D frame | `360bb47` | `d3a3766` |
|---|---:|---:|
| Zen 1.27 (Firefox engine), cold | 3.78 s (3.72 to 3.88) | 1.27 s (1.20 to 1.39) |
| Zen, warm | 2.98 s (2.97 to 3.01) | 0.57 s (0.55 to 0.58) |
| Chrome 159, cold | 1.97 s (1.89 to 2.00) | 1.39 s (1.36 to 1.57) |
| Chrome, warm | 0.44 s (0.43 to 0.47) | 0.31 s (0.30 to 0.34) |

What got worse: the full model is complete later, by 0.32 s (Zen, cold), 0.37 s (Zen, warm), 0.31 s (Chrome, cold) and 0.13 s (Chrome, warm). While it is prepared the page can pause: the longest single pause was 0.33 to 0.40 s in headless Zen and up to 0.62 s in a visible Zen window (3 cold opens), 0.29 to 0.38 s in Chrome on a cold open. Compiling everything at once in Zen would have paused it for about 2.6 s; that is why it links one shader per frame.

**On real devices and browsers, live site, `d3a3766`, 2026-12-22.** Turbofan, 10 cold opens per row (first visit, empty cache), none failed. Time from the start of the navigation to the first 3D frame. Some of the devices were measured at the same time, on two different networks.

| Device | Browser | Connection | Median | Lowest to highest |
|---|---|---|---:|---:|
| MacBook, M5 Pro, macOS 27.3 | Chrome 158 | Ethernet | 0.72 s | 0.66 to 1.01 s |
| same | Zen 1.27 (Firefox engine) | Ethernet | 0.68 s | 0.52 to 1.42 s |
| same | Safari 27.3 | Ethernet | 0.66 s | 0.57 to 3.45 s |
| Galaxy S25 FE, Android 17 | Chrome 151 | Wi-Fi | 1.10 s | 1.01 to 1.46 s |
| same | Firefox 162 | Wi-Fi | 0.99 s | 0.85 to 1.21 s |
| iPad Air 4, iPadOS 27.3 | Safari | Wi-Fi | 0.9 s | 0.9 to 1.0 s |
| same | Chrome 158 | Wi-Fi | 0.8 s | 0.7 to 1.0 s |
| same | Firefox 162.1 | Wi-Fi | 0.8 s | 0.7 to 0.9 s |
| Galaxy A32, Android 16 | Chrome 159 | Wi-Fi | 2.28 s | 2.14 to 2.66 s |
| same | Firefox 162 | Wi-Fi | 1.93 s | 1.67 to 2.61 s |
| Windows PC, RTX 3060 | Chrome 159 | Ethernet | 1.55 s | 1.40 to 1.62 s |
| same | Zen 1.27 (Firefox engine) | Ethernet | 1.64 s | 1.54 to 1.85 s |

The MacBook and S25 FE rows were measured by a second session, on the Mac; the other rows by a session on the Windows PC. The raw rows of this table are not in this repository.

The 3.45 s in Safari is one open with a late first paint; it is kept. On the Windows PC the browser window was hidden and drew on the GPU. On the iPad the value was read from the page's own About dialog, in steps of 0.1 s; when the full model was in could not be read there. Mean time until the full model was in: 2.4 s in Chrome and 4.5 s in Zen on the Windows PC, 2.9 s in Chrome and 2.6 s in Firefox on the A32, 1.0 s, 1.3 s and 1.2 s in Chrome, Zen and Safari on the MacBook, 1.9 s in both browsers on the S25 FE. The commit published after it, `9a251c4`, changes no code of the viewer. On it the sales-page checks (10/10) and the content checks (19/19) were run; two content checks looked for the old rows, failed first and were adapted to the new ones.

## 4. Live site checks

- 2026-12-19: `/`, `/story/` and `/overview/` return 200; `model.glb` and `model-lite.glb` of both products come back with `content-encoding: br`; in Chromium, Firefox and WebKit both products, both rooms, the story page and the sales page show no console errors and no failed requests (no log kept).
- 2026-12-21 (this documentation pass, status codes only): the viewer, `/overview/`, `/story/`, both promo video links and the turbofan's Sketchfab page return 200; the turbofan `model.glb` is served with `content-encoding: br`.
- 2026-12-22, `d3a3766`: `/showroomv2/` returns 200 and its `index.html` is byte for byte the published file (sha256 starts with `1616096712e4`).

## 5. Initial JavaScript, per build

The build fails above 250 kB gzip (`scripts/size-report.mjs:23`). The value is the last line of `npm run build`.

| Build | Initial JS, gzip |
|---|---:|
| `cd1dcbe` (previously published) | 211.9 kB |
| Speed branch (modulepreload of loader, decoder and environment chunks counted) | 238.7 kB |
| With the light model | 239.8 kB |
| Merge with flow and factory | 241.8 kB |
| `53b6002` | 244.5 kB |
| `f217f2e` | 245.7 kB (`build.txt`) |
| `c9f0006` | 247.8 kB |
| `dc6ead6` | 247.9 kB |
| `98946e5` | 248.4 kB, headroom 1.6 kB |
| `d3a3766` | 249.5 kB, headroom 0.5 kB |

Headroom was 5.5 kB at `53b6002`, 4.3 kB at `f217f2e`, 2.2 kB at `c9f0006` and 2.1 kB at `dc6ead6`. The figure leaves out the lazy chunks (rooms, worker, pipework, see [ENGINEERING.md 1.6](ENGINEERING.md#16-initial-javascript-budget)).

## 6. Other recorded numbers

| What | Value | Build |
|---|---|---|
| Light first-open model, turbofan / pump set | 215.8 kB (221,020 B) / 233.0 kB (238,592 B); full 1,156.7 kB / 982.2 kB | `98946e5` (`npm run build` output; `ls -l public/products/*/model*.glb`) |
| Full GLB raw size, turbofan / pump | 1,184,484 B / 1,005,724 B | `98946e5` |
| Turbofan GLB transfer in the speed harness | 667,695 B | `53b6002` (`glbTransfer` in `speed.txt`) |
| Product switch with the hidden copy ready | 187 ms desktop, 181 ms phone profile; copy ready 6.5 s and 5.3 s after the first input | `53b6002` (`scripts/speed-soft.mjs`) |
| Worst frame around the light-to-full swap | 7 ms at 10 Mbit/s and Fast 3G, 56 ms (4x CPU, 10 Mbit/s), 49 ms (slow phone) | `53b6002` (`swapGap` in `speed.txt`) |
