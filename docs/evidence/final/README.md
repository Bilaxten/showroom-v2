# Final test logs

The files in the table below are the logs of the run on `f217f2e`; the section "The published commit `68ee6b3`" under the table covers the newest code and the real-device runs.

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

## The published commit `68ee6b3`

Date 2026-12-21. `68ee6b3` is `a89d8a7` plus: the per-frame ray tests no longer run against every triangle in JavaScript (`src/blockRaycast.ts`, silhouette maths without a call per point), the rebuild of the environment map after the browser drops the graphics context, the new header (product chips under the title, a centred Studio / Hangar or Factory switch), and four fixes found on real devices (tour legend, sheet after a product switch, tap area of the product name, AR close button). The logs of the runs below are not kept in this folder; the numbers are the ones printed. Initial JavaScript: 247.7 / 250 kB gzip.

**Tests, Windows, RTX 3060, headless Chromium.**

On `68ee6b3`: desktop part 180/181 (one red, explained below), layout part 87/87. On `aa62ae9`, which differs from it only by one CSS rule for phones held sideways: interface and polish parts 83/83, scroll story 65/65, light model 22/22, sales page 10/10, and the label-fit check ended without a finding. The rest of the main suite was last run in full on `86864ec` (next paragraph).

The red is the language fade on the intro screen: the check allows a change of 0.12 per frame and read 0.13 in one run and 1.00 (the text appeared in one frame) in another, both during the long run. Run by itself five times on `68ee6b3` it read 0.09 to 0.11, and the build before the header change read 0.10 to 0.12. The cause is older than this commit: after the first input the page builds the hidden copy of the other product, which blocks it for about 350 ms in this test, and the fade shows a jump when the two coincide. Not fixed.

On `86864ec`, `t fast`: 777 checks, 0 failed (smoke 587, landing 10, product2 60, switch 33, lite 22, scroll 65). On the header change (`aa62ae9`): layout part 87/87, product2 60/60, switch 33/33. Firefox and the full WebKit suite were not repeated on this commit; the Firefox and WebKit numbers in the table above are from `f217f2e`.

**Real devices, 2026-12-21, build `86864ec`** (`68ee6b3` adds the story-outline, header and sideways-phone changes).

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

**Not tried.** The new header was not tried on the real iPad, only at iPad sizes in Playwright WebKit and Chromium. AR: on the A32 the session starts, the camera works, the hint shows and closing returns to the page (`a89d8a7`); placing the model on a real floor has not been confirmed and the moved close button was seen and tapped in a real AR session on the published commit.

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
