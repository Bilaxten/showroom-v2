# Final test logs

Code: commit `f217f2e` of the working repository. Run on 2026-12-19, macOS, Apple M5 Pro, headless browsers (Chromium with the GPU through ANGLE/Metal, Playwright Firefox, Playwright WebKit). The logs are kept as the runs printed them; only the contact address of the sales page is replaced by `<contact address>` in `landing.txt`.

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

## The published commit `a89d8a7`

`a89d8a7` changes only the pump casing model, the path of its water flow and the pump's poster images. Repeated on it, Chromium, same day, logs not kept: `smoke-product2` 60/60, `smoke-lite` 22/22, `smoke-switch` 33/33, `smoke-scroll` 64/64, `SMOKE_ONLY=ui,content,story` of `smoke.mjs` 115/115.

`SMOKE_ONLY=desktop,scene,ideas,polish` gave 187/193 while macOS ran a media scan on the same machine. The six reds: fan speed settling, the section slider back at 0, the step from the story into the tour, the share sheet on a phone, closing an isolated part, and the length of camera moves. Three of them (share sheet, isolated part, camera moves) stayed red in a second run; the same suite on `f217f2e` under the same load gave the same three reds and the same 49/52. `f217f2e` had passed all of them in its 553/553 run earlier that day. They were not repeated on `a89d8a7` without that load.

## Reds in the logs of `f217f2e`

Two, both explained:

- **`scroll.txt`**: one check is red, "each leader ends on a visible surface of the part it names (ray)". The machine was loaded by other jobs during that run. Two repeats of the suite right after it, on the same code, passed 64/64. The logs of those two repeats were not kept; the red log is kept instead of a clean one.
- **`webkit.txt`**: the one red is "no console errors or warnings". The messages are Safari's warning that a preloaded font was not used within a few seconds of the load event. It is a console warning about preload timing, not a functional failure; the other 429 checks pass.

`lighthouse.txt` is written by hand from the three printed run lines. A single earlier run taken while the machine was heavily loaded read 54 and is not part of the record.
