# Final test logs

The files in the table below are the logs of the run on `f217f2e`; the sections "The published commit `98946e5`", "The commit `dc6ead6`" and "The commit `c9f0006`" under the table cover the newest code and the real-device runs.

Code of the logs: commit `f217f2e` of the working repository. Run on 2026-12-19, macOS, Apple M5 Pro, headless browsers (Chromium with the GPU through ANGLE/Metal, Playwright Firefox, Playwright WebKit). The logs are kept as the runs printed them; only the contact address of the sales page is replaced by `<contact address>` in `landing.txt`.

| File | Suite | Result |
|---|---|---|
| `build.txt` | `npm run build`, last line is the JavaScript budget | 245.7 / 250 kB gzip |
| `smoke.txt` | `scripts/smoke.mjs`, Chromium | 553/553 |
| `landing.txt` | `scripts/smoke-landing.mjs` (sales page) | 10/10 |
| `product2.txt` | `scripts/smoke-product2.mjs` (second product) | 60/60 |
| `switch.txt` | `scripts/smoke-switch.mjs` (product switch) | 33/33 |
| `lite.txt` | `scripts/smoke-lite.mjs` (light model) | 22/22 |
| `scroll.txt` | `scripts/smoke-scroll.mjs` (scroll story), Chromium | 63/64 in this log, see below |
| `firefox.txt` | `BROWSER=firefox node scripts/smoke.mjs` | 307/307 |
| `webkit.txt` | `BROWSER=webkit node scripts/smoke.mjs` | 429/430, see below |
| `lighthouse.txt` | `LH_RUNS=3 node scripts/lighthouse.mjs`, three runs | 89, LCP 3.65 s |
| `speed.txt` | `scripts/speed-profile.mjs`, **older: commit `53b6002`**, another PC | not repeated on `f217f2e` |

## The published commit `98946e5`

Date 2026-12-21. `98946e5` is `dc6ead6` plus two fixes. Initial JavaScript: 248.4 / 250 kB gzip (headroom 1.6 kB; 247.9 kB at `dc6ead6`). The logs of the runs below are not kept in this folder; the numbers are the ones printed. The `f217f2e` logs in the table above are unchanged. The real iPad and the Samsung A32 have not run `98946e5`.

**Tests on `98946e5`, Windows, headless Chromium.** Main suite 680/680 (desktop, tour, mobile 232; scene, hangar, polish, airflow, AR, embed 202; content, ideas, story 70; interface, layout, fit, dimensions 176), second product 60/60, product switch 33/33, light model 22/22, sales page 10/10, scroll story 64/64. One check (the loading still) failed once in the first run because the test held back only the full model, not the light one; the test was corrected and passed. On the live site the section cut and the Dimensions button were tried in Chromium, Firefox and WebKit on both products, without errors. Full Firefox and WebKit suites were not repeated.

**Section cut.** Section cut without X-ray showed dark fragments on the engine's nacelle at almost every cut value: the flat cut-face caps were also drawn for parts the plane never reaches, and there they fought the thin inner skins at nearly the same depth. Now a cap exists only on a part the plane reaches, the part's own back faces are dropped there through a uniform in the already compiled shader (no recompile), and the cap sits a few depth steps back. Checked at 12 cut values on both products, plus X-ray and Cutaway, five cameras, explode 0 and 50, the rooms and the light model. A new smoke check renders the cut twice with a tiny camera nudge: the old build scores 2.4 to 3.9 on the difference, the new one 0.02.

**Dimensions button.** The Dimensions button could show pressed with no lines on screen (the model exploded even by 1 %, for example after opening an information point). Now it shows pressed only while lines are drawn; a press closes the model with the normal Explode animation and then shows the lines; if no line fits the view, the camera eases back to the default framing; the M key also works while the Explode slider has focus. A random-click script ran about 690 actions over both products, at desktop and phone sizes, without a dead press.

## The commit `dc6ead6` (before the two fixes)

Date 2026-12-21. `dc6ead6` is `c9f0006` plus the cold-start change. Initial JavaScript: 247.9 / 250 kB gzip (headroom 2.1 kB). The logs of the runs below are not kept in this folder; the numbers are the ones printed. The `f217f2e` logs in the table above are unchanged.

**Tests on `dc6ead6`, Windows, headless Chromium, full suite.** Main suite 671/671 (desktop, tour, mobile 232; scene, hangar, polish, airflow, AR, embed 200; content, ideas, story 70; interface, layout, fit, dimensions 169), sales page 10/10, second product 60/60, product switch 33/33, light model 22/22, scroll story 64/64. The live site was opened in Chromium, Firefox and WebKit with both rooms and the language switch, without errors. Firefox and WebKit full suites were not repeated on `dc6ead6`.

**Cold start.** The first frame linked shader programs one after another, because modules installed after the pre-compile had added lights and materials. The background room (Hangar or Factory) painted its big textures on GPU-backed 2D canvases, which blocked the GPU process. Now the programs are linked in parallel after all modules are installed (`src/main.ts`, `src/stage.ts`), and the big textures are painted in a Web Worker on OffscreenCanvas (`src/app/room-paint/`), with a main-thread fallback (one texture per step) when there is no worker, it errors, or it is silent for 8 s. The silence timeout was not exercised in a test. The published commit also splits one floor step in two; that was not re-measured on the PC.

Windows PC (RTX 3060), headless Chromium, cold cache, local server, 2 runs each, `c9f0006` to the first build with the worker:

| Measure | `c9f0006` | with the worker |
|---|---|---|
| Time to ready, engine | 1.79 / 1.82 s | 1.25 / 1.33 s |
| Time to ready, pump | 3.43 / 2.75 s | 1.65 / 1.63 s |
| Longest gap after ready, engine | 188 / 229 ms | 90 / 97 ms |
| Longest gap after ready, pump | 285 / 257 ms | 0 / 63 ms |
| Longest gap after ready, engine, 4x CPU slowdown | 243 / 201 ms | 118 / 111 ms |
| Longest gap after ready, pump, 4x CPU slowdown | 285 / 292 ms | 90 / 90 ms |

0 means no gap above the 50 ms threshold.

Samsung A32 (Chrome, page served from the PC over USB, download cache off, the phone's shader cache not cleared), 3 runs each, published build against `c9f0006`: longest gap while opening, engine 567 to 666 ms before and 300 to 417 ms after, pump 750 to 1150 ms before and 283 to 684 ms after. After opening, engine gaps are about the same (150 to 183 ms before, 117 to 250 ms after). The Hangar is ready after about 12 s on both builds. The real iPad has not run `dc6ead6`.

Picture: Hangar and Factory compared with `c9f0006`, no visible change (mean pixel difference 0.52 and 0.10 of 255; the differing pixels are moving edges and hotspot markers).

## The commit `c9f0006` (before the cold-start change)

Date 2026-12-21. `c9f0006` is `a89d8a7` plus: the per-frame ray tests no longer run against every triangle in JavaScript (`src/blockRaycast.ts`, silhouette maths without a call per point), the rebuild of the environment map after the browser drops the graphics context, the new header (product chips under the title, a centred Studio / Hangar or Factory switch), the language-fade fix, and four fixes found on real devices (tour legend, sheet after a product switch, tap area of the product name, AR close button). The logs of the runs below are not kept in this folder; the numbers are the ones printed. Initial JavaScript: 247.8 / 250 kB gzip.

**Tests, Windows, RTX 3060, headless Chromium.**

On `c9f0006`: desktop part 181/181 (run twice), scene, hangar and polish parts 96/96, product2 60/60, product switch 33/33. On `68ee6b3`, one commit earlier: layout part 87/87. On `aa62ae9`, two commits earlier: interface and polish parts 83/83, scroll story 65/65, light model 22/22, sales page 10/10, and the label-fit check ended without a finding. The rest of the main suite was last run in full on `86864ec` (next paragraph).

`c9f0006` fixes one red of `68ee6b3` (desktop part 180/181): the language fade on the intro screen could jump instead of fading. The room of the current product (Hangar or Factory) is built in the background a few seconds after the page opens, and its longest step held the page for about 200 ms; when that met the fade, the text jumped. The build now waits until the fade is over. The longest pause inside the fade, six loads each in a fresh browser: 37 to 211 ms before, 28 to 36 ms after. An earlier version of this page blamed the hidden copy of the other product; that was wrong.

On `86864ec`, `t fast`: 777 checks, 0 failed (smoke 587, landing 10, product2 60, switch 33, lite 22, scroll 65). On the header change (`aa62ae9`): layout part 87/87, product2 60/60, switch 33/33. Firefox and the full WebKit suite were not repeated on this commit; the Firefox and WebKit numbers in the table above are from `f217f2e`.

**Real devices, 2026-12-21, build `86864ec`** (`c9f0006` adds the story-outline, header, sideways-phone and language-fade changes).

Samsung A32 (Mali-G52, Chrome 159, over USB, real touches by adb). Touch-checked: X-ray, cutaway, airflow, thrust setting, explode slider and reset, dimensions, all six tour steps, part cards, configurator to the quote note, share, Turkish, and the product switch both ways with the new header. No JavaScript errors in 12 scripted scenes. Frame rate before (`a89d8a7`) to after (`86864ec`):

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

iPad Air 4 (Chrome on iOS, which is WebKit; touches by WebDriverAgent). Four alternating runs per build, `a89d8a7` to `86864ec`:

| Scene | fps before | fps after |
|---|---:|---:|
| Engine, studio | 33 to 34 | 53 to 56 |
| Engine, exploding | 25 to 36 | 49 to 57 |
| Hangar | 37 to 38 | 59 |
| Engine story | 17 to 18 | 44 to 47 |
| Pump story | 17 | 51 to 52 |

On `392e8c4`, one run: engine studio 53 to 54, explode 40, Hangar 58, pump 58 to 60, engine story 45, pump story 51. The cause was ray tests against every triangle in JavaScript each frame, not drawing. The fix, `src/blockRaycast.ts`, groups triangles in runs of 32 with bounding boxes and gives the same hits as three.js on 3,600 rays. Touch-checked on `86864ec`: X-ray, cutaway, dimensions, Hangar, tour start, pump, Configure tab, orbit, Turkish.

**Not tried.** The new header was not tried on the real iPad, only at iPad sizes in Playwright WebKit and Chromium. AR: on the A32 the session starts, the camera works, the hint shows and closing returns to the page (`a89d8a7`); placing the model on a real floor has not been confirmed and the moved close button was seen and tapped in a real AR session on `68ee6b3`.

**Fixed because of the device runs.** A black model after the browser drops the graphics context of a background tab (the environment map is rebuilt on `webglcontextrestored`; verified on a desktop by forcing a lost context; on the iPad a tab left two minutes in the background stayed fine after the fix). The tour legend hidden behind the tour card on phones. The sheet under the gesture bar after a product switch. The small tap area of the product name. The AR close button hidden under Chrome's toolbar.

**Known, unexplained.** Once, in a Chrome process on the A32 that had been open for a long time, reflections turned into black and white noise in every build; restarting Chrome removed it and it could not be reproduced (30 reloads, 14 tabs, screen sleep). Chrome on Android shows its own "Translate page?" bar over the header for about 10 s when the phone and page languages differ.

**Film.** The product-switch shot was re-shot for the new header; same links.

## The earlier published commit `a89d8a7`

`a89d8a7` changes only the pump casing model, the path of its water flow and the pump's poster images. Repeated on it, Chromium, same day, logs not kept: `smoke-product2` 60/60, `smoke-lite` 22/22, `smoke-switch` 33/33, `smoke-scroll` 64/64, `SMOKE_ONLY=ui,content,story` of `smoke.mjs` 115/115.

`SMOKE_ONLY=desktop,scene,ideas,polish` gave 187/193 while macOS ran a media scan on the same machine. The six reds: fan speed settling, the section slider back at 0, the step from the story into the tour, the share sheet on a phone, closing an isolated part, and the length of camera moves. Three of them (share sheet, isolated part, camera moves) stayed red in a second run; the same suite on `f217f2e` under the same load gave the same three reds and the same 49/52. `f217f2e` had passed all of them in its 553/553 run earlier that day. They were not repeated on `a89d8a7` without that load.

## Reds in the logs of `f217f2e`

Two, both explained:

- **`scroll.txt`**: one check is red, "each leader ends on a visible surface of the part it names (ray)". The machine was loaded by other jobs during that run. Two repeats of the suite right after it, on the same code, passed 64/64. The logs of those two repeats were not kept; the red log is kept instead of a clean one.
- **`webkit.txt`**: the one red is "no console errors or warnings". The messages are Safari's warning that a preloaded font was not used within a few seconds of the load event. It is a console warning about preload timing, not a functional failure; the other 429 checks pass.

`lighthouse.txt` is written by hand from the three printed run lines. A single earlier run taken while the machine was heavily loaded read 54 and is not part of the record.
