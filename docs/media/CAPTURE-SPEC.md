# Picture list for the README

Seven pictures, taken from the final build. File names and sizes are fixed so the README does not change when they are replaced. Until then the files are stand-ins cut from older pictures (`hero.png`, `phone.png` and the GIFs in this folder). Limits: each file at most about 250 kB, all together under 1.5 MB; WebP, quality 75 to 80. Language is English, theme is the default dark viewer. Use `?film=1` (hides the credit corner line; the credit stays in About), the headless Chromium with GPU flags of `scripts/shoot-*.mjs`, and `&noautoexplode=1` where noted. The credit line of the turbofan must stay visible in at least the header picture (drop `film=1` there).

| File | Size | Address (after the base URL) | Language | Shows |
|---|---|---|---|---|
| `hero-wide.webp` | 1600x640, desktop viewport 1600x1000, cropped to the model and top bar | `#view=xray&airflow=1&lang=en` | en | Turbofan, X-ray with airflow, parts list, header with product chips; no credit crop |
| `cell-explode.webp` | 800x500 | `#explode=70&lang=en` | en | Turbofan taken apart along its axes |
| `cell-xray-flow.webp` | 800x500 | `?product=pump-set#view=xray&airflow=1&lang=en` (water flow; the key `airflow=1` also drives the pump's flow layer, check on the build) | en | Pump with the water path |
| `cell-part-card.webp` | 800x500 | `#hotspot=<id of the combustor point>&noautoexplode=1&lang=en` (ids are in `public/products/turbofan/product.json`) | en | One open part card with "Technical details" |
| `cell-configure.webp` | 800x500 | `?product=pump-set#cfg=m3b2f2&lang=en`, Configure tab open | en | Pump configurator, 11 kW, skid, green |
| `cell-quote-share.webp` | 800x500 | same view, Share menu open (link, QR, PNG, Embed) beside the quote note | en | Quote and share |
| `cell-phone.webp` | 800x500 | phone viewport 390x844 at 3x, `?film=1&lang=en`, sheet half open | en | Phone layout |

A Turkish pair is not needed for the README; the Turkish summary has no pictures.
