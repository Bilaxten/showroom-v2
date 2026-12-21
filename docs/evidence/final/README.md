# Test logs

The logs of the macOS round (2026-12-19), as the runs printed them. Only the contact address of the sales page is replaced by `<contact address>` in `landing.txt`. Counts, the two reds and everything about later builds and real devices are in [../../EVIDENCE.md](../../EVIDENCE.md).

| File | Command | Notes |
|---|---|---|
| `build.txt` | `npm run build` | the last line is the JavaScript budget |
| `smoke.txt` | `node scripts/smoke.mjs`, Chromium | main suite |
| `landing.txt` | `node scripts/smoke-landing.mjs` | sales page |
| `product2.txt` | `node scripts/smoke-product2.mjs` | second product |
| `switch.txt` | `node scripts/smoke-switch.mjs` | product switch |
| `lite.txt` | `node scripts/smoke-lite.mjs` | light first-open model |
| `scroll.txt` | `node scripts/smoke-scroll.mjs`, Chromium | scroll story; this log contains one red |
| `firefox.txt` | `BROWSER=firefox node scripts/smoke.mjs` | |
| `webkit.txt` | `BROWSER=webkit node scripts/smoke.mjs` | this log contains one red |
| `lighthouse.txt` | `LH_RUNS=3 node scripts/lighthouse.mjs` | written by hand from the three printed run lines |
| `speed.txt` | `node scripts/speed-profile.mjs --profiles desktop,medium,medium-phone,3g,phone --runs 3 --no-switch` | an older, separate run on another PC; see EVIDENCE.md 3.2 |
