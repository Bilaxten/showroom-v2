# Showroom v2: interactive 3D product showcase for machine manufacturers

**Live demo: https://bilaxten.art/showroomv2/** · Sales page: https://bilaxten.art/showroomv2/overview/ · Promo video (30 s, 1920x1080): [English](https://drive.google.com/open?id=1WRpI7T-jt-hS7t1fmCwHijKxCkguwllF) · [Turkish](https://drive.google.com/open?id=1KjpSbzhG6eu7OekIIMJkKefcVwO1hSRN)

Vite + TypeScript + three.js, no UI framework. A machine maker gives us one GLB and one `product.json`. Buyers rotate the machine, take it apart, look inside, follow the airflow or the water flow, configure it, share an exact view and ask for a quote. It runs on desktop, tablet and phone. A second page, the scroll story (`story/`), tells the same product as you scroll.

![Turbofan in the viewer: x-ray with airflow, product chips under the title, parts list, hotspots](docs/media/hero.png)

This is the second version of the project. Version 1 was a showcase for a single machine. Version 2 turns it into a reusable product: two products, a measured load budget, a data-driven platform, a scroll story and automated multi-browser checks. The code in this repository is commit `98946e5` (branch `showroomv2`) of the working repository. This repository starts with one commit and the history is not carried over, so the commit hashes named in these documents (`53b6002`, `c1fa09c`, `f217f2e`, `a89d8a7`, `c9f0006` and others) refer to the working repository.

**Which numbers come from which commit.**

- **Published commit `98946e5`, 2026-12-21, tests on this commit and real devices on earlier builds.** `98946e5` is `dc6ead6` plus two fixes: the section cut no longer shows dark fragments on the nacelle, and the Dimensions button shows pressed only while lines are drawn (details in [docs/ENGINEERING.md](docs/ENGINEERING.md) 2 and 3). `dc6ead6` is `c9f0006` plus the cold-start change (programs linked in parallel, room textures painted in a worker; see [Speed](#speed) and [docs/ENGINEERING.md](docs/ENGINEERING.md) 1.10). Tests on `98946e5` (Windows, RTX 3060, headless Chromium): main suite 680/680 (desktop, tour, mobile 232; scene, hangar, polish, airflow, AR, embed 202; content, ideas, story 70; interface, layout, fit, dimensions 176), second product 60/60, product switch 33/33, light model 22/22, sales page 10/10, scroll story 64/64. One check (the loading still) failed once in the first run because the test held back only the full model, not the light one; the test was corrected and passed. On the live site the section cut and the Dimensions button were tried in Chromium, Firefox and WebKit on both products, without errors. Full Firefox and WebKit suites were not repeated. The real-device runs below are older.
- **Real devices, build `c9f0006` lineage.** Samsung A32 (Chrome 159, over USB, real touches by adb) and iPad Air 4 (Chrome on iOS, which is WebKit; touches by WebDriverAgent) were run on build `86864ec`, which is `c9f0006` before the story-outline, header and sideways-phone changes. On the iPad the frame rate rose from 33 to 34 fps to 53 to 56 in the engine studio and from 17 to 18 fps to 44 to 47 in the engine story, because the per-frame ray tests no longer run against every triangle in JavaScript. The new header (product chips under the title, a centred Studio / Hangar switch) was **not** tried on the real iPad, only at iPad sizes in Playwright WebKit and Chromium. Tests on `86864ec` (Windows, RTX 3060, headless Chromium, `t fast`): 777 checks, 0 failed. Details and the per-scene numbers: [docs/evidence/final/](docs/evidence/final/README.md) and [Known limits](#known-limits). Initial JavaScript 248.4 kB gzip of 250 at `98946e5`.
- **Earlier test round, `f217f2e`, 2026-12-19, macOS (Apple M5 Pro), headless browsers.** Chromium main suite 553/553, sales page 10/10, second product 60/60, product switch 33/33, light model 22/22, scroll story 64/64, Firefox 307/307, WebKit 429/430. Two reds are in the logs and explained: one ray check of the scroll story was red in the long run while the machine was loaded (two repeats right after were 64/64), and the one WebKit red is Safari's console warning that a preloaded font was not used within a few seconds. Lighthouse mobile: 89, LCP 3.65 s. Initial JavaScript 245.7 kB gzip of 250 at that commit. Logs and notes: [docs/evidence/final/](docs/evidence/final/README.md).
- **`a89d8a7` is `f217f2e` plus one model fix:** the casing of the pump, its water path and its poster images. Repeated on it in Chromium: second product 60/60, light model 22/22, product switch 33/33, scroll story 64/64, the interface, content and story parts of the main suite 115/115. The full main suite, Firefox, WebKit and Lighthouse were not repeated. In the remaining parts of the main suite, timing checks were red while the Mac was busy with a system media scan; three of them were repeated on `f217f2e` under the same load and were red there too (details in the notes of the final logs).
- **Download-speed measurements are older: commit `53b6002`**, another PC (Windows, RTX 3060). They were not repeated on `f217f2e`. Commits since then changed the load path in small ways (a rounded nacelle shell, a second visit that starts on the cached full model, rooms built in steps). The one comparison made on the final machine, Lighthouse on `f217f2e` against the version before it (`c1fa09c`), gives the same score and LCP (89, 3.65 s both).
- **Real devices:** see the first bullet and [Known limits](#known-limits). Older device runs (`c1fa09c`, iPad on earlier builds) are kept only where they are still useful and are dated.

## What stands out, and how to check each point in under a minute

| Point | Check |
|---|---|
| A cold first open shows a live model after about 0.3 s on desktop, 0.9 s at 10 Mbit/s, 4.8 s on emulated Fast 3G (measured on `53b6002`) | Read `docs/evidence/final/speed.txt`, or [Speed](#speed) below. Same method as the published version's `docs/evidence/speed/before.md` |
| The first visit's JavaScript is capped in the build: 248.4 kB gzip against 250 kB (245.7 kB at `f217f2e`) | Last line of `docs/evidence/final/build.txt`, or `npm run build` |
| A product is data: one GLB plus one validated JSON, both languages enforced | `node scripts/validate-product.mjs pump-set`; steps in [docs/ADDING-A-PRODUCT.md](docs/ADDING-A-PRODUCT.md) |
| Switching products takes 0.18 s once the hidden copy is ready (measured on `53b6002`) | `node scripts/speed-soft.mjs`; `scripts/smoke-switch.mjs` (33 checks, all pass on `f217f2e` and on `86864ec`) |
| The scroll story uses native scrolling and accepts only one validated message from its parent window | Open `story/` (local: `npm run dev`, then `/story/`); read `src/story/messages.ts` (18 lines) |
| The pump's water runs through the real pipes of a dressed pump room, next to a 1.8 m worker for scale; the Hangar is dressed the same way | Open `?product=pump-set#env=factory`, switch to X-ray; code in `src/waterFlow.ts`, `src/app/factory-parts/pipework.ts`, `src/app/factory-parts/dressing.ts`, `src/app/hangar-parts/ground*.ts` |
| 553 smoke checks pass on `f217f2e`, plus five more Chromium suites, and Firefox and WebKit; on `86864ec` the fast tier ran 777 checks with 0 failed (Windows, Chromium) | `docs/evidence/final/` ([index](docs/evidence/final/README.md)) |
| Every third-party asset is listed with author and licence | `public/env/README.txt`, [Licences and credits](#licences-and-credits) |
| The project says openly how it was built | [How the work is run](#how-the-work-is-run) |

How to read the rest:

| If you want to check... | Open |
|---|---|
| Every requirement of the project, with the proof | [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) (summary table below) |
| Speed numbers and how to reproduce them | [Speed](#speed) and [docs/ENGINEERING.md#1-speed](docs/ENGINEERING.md#1-speed) |
| How it was tested | [Quality operations](#quality-operations) and [docs/ENGINEERING.md#4-quality-operations](docs/ENGINEERING.md#4-quality-operations) |
| Keys, URL hash, `product.json` fields, AR, embed parameters | [docs/REFERENCE.md](docs/REFERENCE.md) |
| What is not done | [Known limits](#known-limits) |
| How to add a product | [docs/ADDING-A-PRODUCT.md](docs/ADDING-A-PRODUCT.md) |

## Türkçe özet

Showroom v2, makine üreticileri için tarayıcıda çalışan etkileşimli bir 3B ürün vitrinidir (Vite, TypeScript, three.js). Üretici bir GLB modeli ile bir `product.json` dosyası verir; alıcı makineyi döndürür, yakınlaştırır, parçalarına ayırır, içine bakar (X-ray ve kesit), hava veya su akışını izler, ürünü yapılandırır, bulunduğu görünümü bağlantı, QR veya PNG olarak paylaşır ve seçtiği yapılandırma için teklif ister. Telefonda, tablette ve bilgisayarda çalışır; destekleyen telefonlarda AR ile ürün odada görülebilir; üreticinin kendi sitesine iframe ile gömülebilir. Arayüz Türkçe ve İngilizcedir. `story/` sayfası aynı ürünü kaydırdıkça anlatır.

Projenin her şartı karşılandı ve kanıtı [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) dosyasında, yeniden üretme komutlarıyla birlikte duruyor. Bunun ötesinde: iki ürün (turbofan ve kod ile üretilmiş pompa grubu), ürünler arası 0,18 sn'lik geçiş, ortamlar (stüdyo, hangar, fabrika; ikisi de el yapımı, düşük poligonlu yer ekipmanıyla donatıldı, aynı 1,8 m'lik işçi ölçek için durur ve pompanın suyu gerçek borulardan akar), hikâye turu, kaydırmalı hikâye sayfası, canlı yapılandırıcı (`#cfg=` paylaşım kodu), ölçü çizgileri, AR, gömme (embed) modu ve yeni ürünü yalnızca veri dosyası ile eklemeyi sağlayan, derleme sırasında doğrulanan bir ürün şeması.

İlk açılış (soğuk önbellek, taklit edilmiş ağ ve işlemci profilleri, 3 ölçümün ortancası): masaüstünde 288 ms, 10 Mbit/s'de 865 ms, Fast 3G'de 4,81 sn, yavaş telefon profilinde 4,35 sn. Bu süre, önce hafif bir model gösterilerek elde edilir; tam model Fast 3G'de 7,46 sn, yavaş telefonda 6,65 sn'de yerine gelir. Bu bedeli [Speed](#speed) bölümünde açıkça yazdık. İlk açılıştaki JavaScript derleme sırasında 250 kB gzip sınırına karşı denetlenir (şu an 247,9 kB). Ölçümler ve betikler [docs/ENGINEERING.md](docs/ENGINEERING.md) içinde.

Kalite süreci: iki aşamalı test katmanı (`./t fast`, `./t full`). Tam tur 19 Aralık 2026 sürümünde koştu (`f217f2e`, macOS, başsız tarayıcılar) Chromium'da 553 duman testi, ek paketlerle birlikte satış sayfası 10/10, ikinci ürün 60/60, ürün geçişi 33/33, hafif model 22/22, kaydırmalı hikâye 64/64; Firefox 307/307, WebKit 429/430 (tek kırmızı, Safari'nin "önyüklenen yazı tipi birkaç saniye içinde kullanılmadı" konsol uyarısı). Kırpılmış etiket ve bölünmüş kelime denetimi iki dilde ve dört genişlikte yapılır. Gerçek cihazlarda 21 Aralık 2026'da `86864ec` derlemesi denendi: Samsung A32 (Chrome 159, USB üzerinden, adb ile gerçek dokunuşlar) ve iPad Air 4 (iOS'ta Chrome; dokunuşlar WebDriverAgent ile). A32'de X-ray, kesit, hava akışı, parçalara ayırma, ölçüler, altı adımlı tur, parça kartları, yapılandırıcı, paylaşma, Türkçe ve ürün geçişi dokunularak denetlendi; 12 betikli sahnede JavaScript hatası çıkmadı. iPad'de motor stüdyosu 33-34 fps'ten 53-56'ya, motor hikâyesi 17-18 fps'ten 44-47'ye çıktı; neden çizim değil, her karede her üçgene yapılan ışın testiydi. Yeni başlık (ürün çipleri ve ortadaki Stüdyo / Hangar anahtarı) gerçek iPad'de denenmedi, yalnızca iPad boyutlarında Playwright WebKit ve Chromium'da. AR'da A32'de oturum açılıyor, kamera çalışıyor ve kapatınca sayfaya dönülüyor; taşınan kapatma düğmesi `68ee6b3` sürümünde gerçek bir AR oturumunda dokunularak denendi, modelin gerçek bir zemine yerleşmesi ise henüz görülmedi. `86864ec` üzerinde Windows'ta (RTX 3060, başsız Chromium) hızlı katman 777 denetim, 0 başarısız. Firefox ve tam WebKit paketi bu sürümde yinelenmedi. Proje Claude Code ile yapıldı; süreç [How the work is run](#how-the-work-is-run) bölümünde. Bilinen eksikler de açıkça listelendi.

## What a buyer gets

| Capability | Where it lives |
|---|---|
| Orbit, zoom, pan; the camera frames the model's exact bounding box on any screen shape | `src/stage.ts`, `src/app/framing.ts` |
| Exploded view along each part's own axis, staggered; part animation (rotate, translate) | `src/rig.ts`, `src/motion.ts`, `product.json` `explode`, `animations` |
| Normal, X-ray and Cutaway views; live section cut through the model | `src/app/viewmode.ts`, `src/app/section.ts` |
| Information points with a short part card (name, two lines, quote button; figures and sources under "Technical details"), camera fly-to, previous/next | `src/hotspots.ts`, `src/app/cards.ts` |
| Guided tour and a story chapter ("How thrust is made"), skippable | `src/tour.ts`, `src/app/story.ts` |
| Airflow (turbofan) and water flow (pump) layers; in the Factory the water follows the real pipes | `src/airflow.ts`, `src/waterFlow.ts`, `src/flowLayer.ts`, `src/app/factory-parts/pipework.ts` |
| Studio, Hangar (turbofan) and Factory (pump) environments; both rooms are dressed with static, original low-poly equipment and hold a 1.8 m figure for scale | `src/app/environment.ts`, `src/app/hangar.ts`, `src/app/hangar-parts/ground*.ts`, `src/app/factory.ts`, `src/app/factory-parts/dressing.ts` |
| Product chips under the header title switch the product (a "Change product" button from 4 products on); hidden copy of the other product for a 0.18 s switch | `src/app/switcher.ts`, `src/app/peer.ts` |
| "Parts / Configure" tabs; configurator with a share code; "Request a quote for this setup" carries the configuration | `src/app/configure.ts`, `src/app/configurator.ts`, `src/app/quote.ts` |
| Quote button stays in the phone header | `src/ui3.css` (`.quote-btn`, max-width 720 px) |
| One Share menu: link, QR code (not on phones), PNG with the licence line, Embed | `src/app/share.ts`, `src/app/qr.ts`, `src/app/snapshot.ts`, `src/app/embedConfig.ts` |
| One "Help & about" menu (About is its first item) | `src/app/helpmenu.ts` |
| Dimension lines with a sourced real figure | `src/app/dimensions.ts` |
| AR: iOS Quick Look, Android in-page WebXR, two sizes | `src/app/ar.ts`, `src/app/xr.ts` |
| Embed mode for a manufacturer's own site, with a snippet generator | `src/app/embed.ts`, `src/app/embedConfig.ts` |
| Scroll story: native scrolling, own posters, reduced-motion and no-WebGL fallbacks, embed snippet with a validated message | `story/index.html`, `src/story/`, `scripts/smoke-scroll.mjs` |
| English and Turkish, locale-formatted numbers | `src/i18n.ts`, `src/i18n2.ts`, `src/format.ts` |
| Phone layout: one dock row, a draggable bottom sheet, 44 px touch targets | `src/ui2.css`, `src/ui3.css`, `src/sheet.ts` |

Status: everything above is in the code of this repository (`98946e5`). Its base, `53b6002` (branch `v2-int`), merged the branches `v2-speed`, `v2-flow`, `v2-factory`, `v2-ui2` and `v2-story`; `git log --merges --oneline` in the working repository lists the merges. Real-device checks and what is still unconfirmed: see [Known limits](#known-limits).

## Requirements at a glance

The project asked for ten things. Full table with commands: [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).

| # | Requirement | Delivered | Proof |
|---|---|---|---|
| 1 | Open-licence industrial model | Turbofan, CC BY 4.0, credited in the corner line, About and the PNG export; second product is original work (MIT) | [Licences](#licences-and-credits), `public/env/README.txt` |
| 2 | Rotate and zoom | Orbit, zoom, pan, pinch; framing checks per aspect ratio | `scripts/smoke.mjs` |
| 3 | At least 3 information points | 6 on the turbofan, 7 on the pump set | `public/products/*/product.json` |
| 4 | Part animation and exploded view | 7 turbofan and 5 pump animations; explode slider and "Explode all" | `product.json` `animations`, `explode` |
| 5 | Works on a phone | Phone layout; emulated phone sizes and three browser engines on the suites of `f217f2e`; on `86864ec` a real Samsung A32 and a real iPad Air 4, touch-checked (the new header was not tried on the iPad) | [Quality operations](#quality-operations), [Known limits](#known-limits) |
| 6 | First open under 5 s on a medium connection | Live model after 0.87 s at 10 Mbit/s and 1.50 s with a phone CPU profile (both emulated, `53b6002`); full model 1.21 s | [Speed](#speed) |
| 7 | Public link | https://bilaxten.art/showroomv2/ | Checked 2026-12-19: the viewer, `story/` and `overview/` return 200; the full and the light `.glb` of both products are served with `content-encoding: br`; three browsers, no console errors, no failed requests ([REQUIREMENTS.md](docs/REQUIREMENTS.md)) |
| 8 | Code on GitHub | This repository | |
| 9 | 30 s 1920x1080 MP4 | 30.000 s, 1920x1080, 30 fps, H.264 + AAC; English and Turkish versions | [English](https://drive.google.com/open?id=1WRpI7T-jt-hS7t1fmCwHijKxCkguwllF) · [Turkish](https://drive.google.com/open?id=1KjpSbzhG6eu7OekIIMJkKefcVwO1hSRN) |
| 10 | No client data | None used | search the repository |

## Speed

The requirement is "first open under 5 seconds on a medium connection". We treat 10 Mbit/s as medium. We measured with a scripted Chromium under network and CPU throttling (emulated, not real devices), cold and warm cache, medians of 3 runs, and we publish the rows that are worse than before.

Method, the same for the published version and this one: `scripts/speed-profile.mjs`, Chromium with the GPU on, a local brotli server that sends the live host's cache headers. "First live model" is `body[data-state=ready]`: a live model is drawn and Inspect is usable. Profiles:

| Profile | Network | CPU and screen |
|---|---|---|
| desktop | none | 1x, 1440x900 |
| 10 Mbit/s | 10 Mbit/s down, 5 up, 40 ms RTT | 1x, 1440x900 |
| 10 Mbit/s, phone CPU | same link | 4x slower, 390x844 at 3x, touch |
| Fast 3G | 1.6 Mbit/s, 562 ms RTT | 1x |
| slow phone | Slow 4G, 1.6 Mbit/s, 150 ms RTT | 4x slower, 390x844 at 3x, touch |

These rows are from commit `53b6002` and were not repeated on `f217f2e` (see the list under the title).

Cold open, empty cache:

| Profile | Published version (`cd1dcbe`): live model | `53b6002`: first live model | `53b6002`: full model in place |
|---|---:|---:|---:|
| desktop | 527 ms | **288 ms** | 288 ms |
| 10 Mbit/s | not measured in `before.md` | **865 ms** | 1.21 s |
| 10 Mbit/s, phone CPU | not measured in `before.md` | **1.50 s** | 2.02 s |
| Fast 3G | 7.2 s | **4.81 s** | 7.46 s |
| slow phone | 7.5 s | **4.35 s** | 6.65 s |

Sources: `docs/evidence/final/speed.txt` (commit `53b6002`), `docs/evidence/speed/before.md` (published version, 3 runs), `docs/evidence/speed/after.md` (method, and the light-model rows against the build without it). The published version had no 10 Mbit/s profile in the same method. Its own earlier baseline, a different run on a v1 build (headless Chromium, RTX 3060, 10 Mbit/s, 40 ms RTT), read ready at 1.9 s on desktop and 3.0 s with a phone CPU: [docs/ENGINEERING.md](docs/ENGINEERING.md#13-the-5-second-bar-and-the-10-mbits-baseline).

Second visit, warm cache, interactive: desktop 201 ms (published 641 ms), 10 Mbit/s 379 ms, Fast 3G 2.49 s (3.7 s), slow phone 1.19 s (3.4 s).

**The trade-off, stated plainly.** The first live model is now a light copy (about 220 kB, about 10 % of the triangles, same part names). The full model downloads next to it and replaces it part by part, without a visible change. This brings the first live model on Fast 3G from 7.2 s to 4.81 s and on the slow phone from 7.5 s to 4.35 s. The price is that the full model arrives later than it would without the light copy, because both share the link and the page loads 1.18 to 1.20 MB instead of 1.03 to 1.06 MB. The same build without the light model had the full model at 6.5 s on Fast 3G and 6.2 s on the slow phone (`after.md`, "before" columns of the lite section). With it: 7.46 s and 6.65 s. Against the published version, Fast 3G is 0.26 s later (inside the noise `after.md` states for 3G runs) and the slow phone is 0.9 s earlier. On the emulated Fast 3G profile the first live model is under the 5 s bar by 0.2 s: read that as "close to the bar", not as a guarantee. Poster and name still paint at about 1.65 s (Fast 3G) and 1.2 s (slow phone), as before.

**Product switch.** Once the hidden copy of the other product is ready, switching takes 187 ms on desktop and 181 ms on the phone profile. The copy is ready 6.5 s and 5.3 s after the first input (measured by `scripts/speed-soft.mjs`). Before that, and on Data Saver, 2g, below 4 GB device memory and in embeds, a page reload runs instead. The published version needed 0.9 to 1.1 s on desktop and 3.4 to 6.4 s on the phone profile (`before.md`).

**Lighthouse**, mobile, local, simulated Slow 4G, median of 3 (`LH_RUNS=3 node scripts/lighthouse.mjs`), on `f217f2e`, macOS (Apple M5 Pro), 2026-12-19: performance 89, LCP 3.65 s, TTI 5.22 s, FCP 0.90 s, TBT 75 ms, 1818 kB in 25 requests. The three runs are in `docs/evidence/final/lighthouse.txt`. The version before (`c1fa09c`), measured the same way on the same machine: 89, LCP 3.65 s. Earlier numbers on another PC (78 on `53b6002`, 76 to 80 for the published version) are not comparable with these. A first run in a fresh browser scores lower, and so does a loaded machine (one run read 54, it is not counted). Google's own PageSpeed service uses other hardware and can differ.

**Initial JavaScript:** 248.4 kB gzip against a 250 kB budget that fails the build (`scripts/size-report.mjs:23`; printed by `npm run build` on `98946e5`; 247.9 kB on `dc6ead6`, 247.8 kB on `c9f0006`). It was 245.7 kB at `f217f2e` (`docs/evidence/final/build.txt`) and 244.5 kB at `53b6002`.

**Cold start (`dc6ead6`).** The first frame linked shader programs one by one and the background room painted its big textures on GPU-backed canvases. Programs are now linked in parallel and the room's textures are painted in a Web Worker (with a main-thread fallback). On the Windows PC (headless Chromium, cold cache, 2 runs each) the pump was ready after 1.65 and 1.63 s instead of 3.43 and 2.75 s, and the engine after 1.25 and 1.33 s instead of 1.79 and 1.82 s. On the Samsung A32 the longest gap while opening fell from 567 to 666 ms to 300 to 417 ms (engine) and from 750 to 1150 ms to 283 to 684 ms (pump). Numbers, method and limits: [docs/ENGINEERING.md](docs/ENGINEERING.md) 1.10.

What is in the load path, each with a file to check:

- **Order.** The page requests `product.json` at the first parse. The model files start one frame after the first paint (`index.html`, the `painted` promise), so the first screen has the link to itself. The other product's files and its hidden copy are prepared after the visitor's first input, or after 10 s without input (`src/app/prefetch.ts`, `IDLE_MS`). The Hangar or Factory room and the airflow layer are built only after the light-to-full swap (`src/app/environment.ts`).
- **Light model.** `scripts/make-lite.mjs` runs before every build and writes `model-lite.glb` per product: turbofan 215.8 KiB (full 1,156.7 KiB), pump set 233.0 KiB (full 982.2 KiB), same node names. `src/loader.ts` and `src/app/lod.ts` build the viewer on whichever model arrives first. The swap is sliced over several frames; worst frame around it was 7 ms at 10 Mbit/s, 49 to 56 ms with the phone CPU (`swapGap` in `speed.txt`).
- **Rounded nacelle shell.** The turbofan's outer shell meshes are smoothed once the full model has loaded: each triangle is split in four twice (once on touch screens) along the curve the vertex normals describe. It adds about 23k triangles and takes about 13 ms; nothing is downloaded. It applies to the full model only (`src/roundShell.ts`, `model.round` in `public/products/turbofan/product.json`).
- **A second visit starts on the cached full model.** When the full model is in the cache, the loader waits up to 40 ms for it instead of starting on the light copy (`src/loader.ts`).
- **Budget gate.** `npm run build` fails above 250 kB gzip.
- **GLB.** Meshopt-compressed, WebP textures for the pump: `scripts/optimize-model.mjs`. Turbofan GLB 1,184,484 B raw, pump 1,000,492 B raw (`ls -l public/products/*/model.glb`). Transfer in the harness: 667,695 B for the turbofan.
- **Cache.** A manifest with content hashes is baked into `index.html`; files are requested as `file?v=<hash>` with `force-cache` (`vite.config.ts` `speedManifest`, `src/app/prefetch.ts`).
- **Poster first.** Pre-rendered posters per screen shape (`public/poster/`, `scripts/make-posters.mjs`) fill the screen before WebGL exists.

Reproduce: `npm run build && node scripts/speed-profile.mjs --profiles desktop,medium,medium-phone,3g,phone --runs 3 --no-switch`. Details and caveats: [docs/ENGINEERING.md](docs/ENGINEERING.md#1-speed).

## Visual quality

| Choice | Evidence |
|---|---|
| ACES filmic tone mapping at exposure 0.9 (1.0 clipped the nacelle to white) | `src/stage.ts:180-181` |
| Studio HDRI (Poly Haven CC0, 128x64, 27 kB), satin PBR metals, key light with a real shadow map, plus a baked contact shadow | `src/stage.ts`, `public/env/studio.hdr` |
| Rounded nacelle: the outer shell is subdivided at load time on the curve the normals describe (+23k triangles, about 13 ms, nothing downloaded) | `src/roundShell.ts`, `model.round` in `public/products/turbofan/product.json` |
| The slow turn of the intro runs on time, not on frames: the frame time is smoothed, so a 120 Hz screen turns at the same speed and one late frame is made up over the next ones | `src/stage.ts` (`turnDt`) |
| Light strength per mode (exploded, X-ray, focus, hot gas) changes intensities only, so no shader recompiles | `src/app/lighting.ts` |
| X-ray and Cutaway as faded, depth-aware shells; hotspots no longer hide behind faded parts | `src/app/viewmode.ts` |
| Airflow and water flow as drawn streamlines along computed paths with a frame-time guard, not a simulation (stated on screen and in the docs) | `src/airflow.ts`, `src/waterFlow.ts` |
| Restraint: no post-processing passes, no bloom, no glow. `grep -rn "EffectComposer\|UnrealBloom" src` returns nothing | reproduce with that command |
| Pump set modelled entirely in code: 15 parts, chamfered edges, PBR materials, procedural textures, no image files stored | `scripts/model/build-pump-set.mjs` (690 lines) |
| Hangar: a procedural maintenance hangar with an aircraft wing, the same 1.8 m worker as the Factory, and static low-poly ground equipment (parked airliners, passenger stairs trucks, ground vehicles, tool chests, pegboard tool walls; about 24k triangles in 4 draw calls). All original work, no third-party model for the dressing. Both rooms are built in small steps, one per idle slot, so no frame is held for long while the intro turns | `src/app/hangar.ts`, `src/app/hangar-parts/ground*.ts`, `src/app/hangar-parts/figure.ts`, `src/app/environment.ts` (`breathe`) |
| Factory: a procedural pump room, dressed with a standby pump, a wall header with valves and a strainer, switchgear, a workbench with a tool wall, a sump with a rail and a hoist (about 55k triangles in the room, all original work); flanged pipework that meets the model's real flange faces, the water running through those pipes, a 1.8 m worker (CC BY 4.0, 117 kB; the same file serves the Hangar) | `src/app/factory.ts`, `src/app/factory-parts/dressing.ts`, `src/app/factory-parts/pipework.ts`, `src/waterFlow.ts`, `public/env/factory-worker.glb`, `scripts/bake-worker.mjs` |

## Customer feel and sales UX

- **Interface round 2.** The product chips under the header title are the product switcher (`src/app/switcher.ts`; from 4 products on, a "Change product" button opens a menu), and the Studio / Hangar switch is centred in the header. The left panel has "Parts | Configure" tabs; on a phone the sheet has the same two tabs (`src/app/configure.ts`). The quote request is made for the chosen setup: the Configure tab ends with "Request a quote for this setup", and the request carries the configuration summary and code (`src/app/quote.ts`). On a phone the quote button stays in the header (`src/ui3.css`). Embed is an item of the Share menu (`src/app/share.ts`). Help and About are one "Help & about" menu (`src/app/helpmenu.ts`). The part card shows the name, two lines and the quote button; figures and sources sit under "Technical details" (`src/app/cards.ts`).
- **Guided tour and story**, one entry point, any drag pauses it; no blocking tutorial, a one-line hint that fades after the first gesture.
- **Configurator** for the pump set (motor 5.5 / 7.5 / 11 kW, baseplate, paint: 3 x 2 x 3 = 18 configurations). The state is a short code in the URL, `#cfg=m3b2f2`: `src/app/configurator.ts:29` (`parseConfig`). No backend; the request goes to the manufacturer's own `mailto:` or form URL set in `product.json`.
- **Share**: copy link (all view state is in the hash), QR code, PNG with the CC BY credit drawn into the corner.
- **Dimensions**: engineering-style lines whose real figures need an official source, enforced by the validator (`scripts/validate-product.mjs:197-215`).
- **AR** on capable phones; **embed mode** with a generator for the iframe snippet and `accent`, `lang`, `env`, `tools` parameters.
- **EN/TR** everywhere, browser language by default; every text in `product.json` must exist in both languages or the build fails.
- **Phone**: one dock row with 44 px-high controls, a bottom sheet, and a check that the model keeps at least 42 % of the screen height with a card open (`scripts/smoke-ui.mjs`).
- **Fit check.** `scripts/smoke-fit.mjs` looks for clipped or ellipsised label text, words broken across lines, a product title of more than two lines, short labels that wrap, empty buttons and an unreadable credit line, at 360, 390, 820 and 1280 px, in English and Turkish.

## Scroll story (`story/`)

A page that tells the product as you scroll: whole, taken apart, then the air (turbofan) or the water (pump set). Local address `/story/`, with `?product=turbofan|pump-set` and `?lang=tr`. The build writes `story/index.html` (`docs/evidence/final/build.txt`) and `scripts/publish-site.sh` copies the whole build, so the published address is `https://bilaxten.art/showroomv2/story/` (returns 200, checked 2026-12-19).

| Property | Where it is |
|---|---|
| Native scrolling. Nothing calls `preventDefault` on wheel or touch; the canvas is `touch-action: pan-y`. A sideways drag turns the machine up to 26 degrees and it springs back | `src/story/main.ts`, `src/story/scene.ts`, `src/story/story.css`; check `grep -rn preventDefault src/story` |
| Renders only while something changes, and not while off screen or in a hidden tab | `src/story/scene.ts` |
| Reduced motion: every panel is a still state, no scroll fading, nothing spins | `src/story/main.ts`; 4 checks in `scripts/smoke-scroll.mjs` |
| No WebGL: the poster stays, all text panels and both actions remain | `scripts/smoke-scroll.mjs` ("without WebGL") |
| Its own posters per aspect (desktop, portrait, phone) and product | `public/poster/story-*.webp`, `scripts/story-posters.mjs` |
| Embed snippet: a tall host section with a sticky iframe (`?embed=1&mode=scroll`) and a script of about 1 kB that posts the scroll progress | `src/story/embedSnippet.ts`, `story/embed-demo.html` |
| The iframe accepts one message shape, `{ type: 'showroom-scroll', progress }`, only from its parent window and only a finite number in [0, 1]; the smoke test sends 15 invalid messages and all are rejected | `src/story/messages.ts`, `scripts/smoke-scroll.mjs` |

Final run on `f217f2e`, Chromium: 64/64 checks. The long final run (`docs/evidence/final/scroll.txt`) shows one red, a ray check ("each leader ends on a visible surface of the part it names"), taken while the machine was loaded; two repeats right after were 64/64 and their logs were not kept. Firefox and WebKit ran the main suite on `f217f2e`; the scroll story on those two engines was last run at `53b6002`, before the merge (`SMOKE_BROWSER=firefox node scripts/smoke-scroll.mjs`, `SMOKE_BROWSER=webkit ...`; no log kept).

## Platform: a new product is data

A product is `public/products/<id>/model.glb` plus `product.json` (schema v1). The build validates it against the GLB (node names, variants, materials, both languages, a source on every spec) and fails on any error. It also builds the product's light model. Steps, with commands: [docs/ADDING-A-PRODUCT.md](docs/ADDING-A-PRODUCT.md). The second product shows it: the pump set shipped with no engine change for loading; a configurator, environments and a flow layer were added as data.

## Quality operations

| Practice | How to check |
|---|---|
| Two test tiers: `./t fast` (type check, production build with the budget gate, six browser suites) and `./t full` (fast plus Lighthouse mobile) | `./t list`, the `t` script |
| 18 smoke scripts (`scripts/smoke*.mjs`) covering desktop, tour, phone layout, hangar, story, dimensions, embed, AR, landing page, product switch, light model, scroll story, label fit | `ls scripts/smoke*.mjs` |
| Final run on `f217f2e`, Chromium: smoke 553/553, landing page 10/10, second product 60/60, product switch 33/33, light model 22/22, scroll story 64/64 (see the note under the table) | `docs/evidence/final/smoke.txt`, `landing.txt`, `product2.txt`, `switch.txt`, `lite.txt`, `scroll.txt` |
| Three engines: `BROWSER=firefox` and `BROWSER=webkit` switch the same suite. On `f217f2e`: Firefox 307/307, WebKit 429/430 (the one red is Safari's console warning that a preloaded font was not used within a few seconds) | `docs/evidence/final/firefox.txt`, `webkit.txt`; `scripts/smoke.mjs:93-95` |
| Real devices, 2026-12-21, build `86864ec`: Samsung A32 (Chrome 159 over USB, real touches by adb) and iPad Air 4 (Chrome on iOS, touches by WebDriverAgent): touch checks, 12 scripted scenes without JavaScript errors on the A32, frame rates before and after. Older: the A32 ran `c1fa09c` (first model at 2.5, 1.2 and 1.6 s on cold loads) and the iPad ran earlier builds | [docs/evidence/final/README.md](docs/evidence/final/README.md); `scripts/qa3-ipad.mjs`, `scripts/qa3-device.mjs` (the punch list of that round stays in the owner's working notes and is not part of this repository) |
| Full-surface sweep, EN and TR, desktop, iPad and phone (101 screenshots, layout lint) | `scripts/qa2-sweep.mjs` (its punch list is not part of this repository either) |
| Licence audit of every shipped asset | `public/env/README.txt` |

Notes on the final run. (1) `scroll.txt` has one red, a ray check of the scroll story, from the loaded machine; two repeats of that suite right after were 64/64 (logs not kept). (2) `webkit.txt` has one red, Safari's "preloaded font not used within a few seconds" console warning. (3) Live check on 2026-12-19, Chromium, Firefox and WebKit, both products, both rooms, the story page and the sales page: no console errors, no failed requests (no log kept).

## How the work is run

This project was built with Claude Code (Anthropic's coding agent), by one person who made the product and design decisions. What the repository itself shows:

- **Planning and review by a lead session.** One Claude Code session planned the work in packages, wrote a brief for each and reviewed the results. It made small code changes itself; larger ones went to agents. The brief and result of each package are not in this repository; what remains is the history.
- **A separate worktree and branch per package.** The packages `v2-speed`, `v2-flow`, `v2-factory`, `v2-ui2` and `v2-story` were built in parallel, each in its own git worktree, and merged into `v2-int` after their own checks. `git log --merges --oneline` in the working repository shows the merge commits (23 in its history, 5 of them for these packages); this repository does not carry that history.
- **Agents build.** Each package went to a fresh agent with a written brief; finished agents were retired, not reused. Harder decisions went to a stronger model, routine edits to a faster one. The repository keeps the output (the code) and the commit messages, not the agent logs.
- **Tests last.** The `t` script has two tiers. A package is built completely first, then `./t fast` runs once. The lead runs `./t full` once per round. Slow suites are not run after every small edit. The final counts are in [Quality operations](#quality-operations).
- **Frame-by-frame visual review.** Each visual change is rendered by a script and looked at as screenshots or frame strips: `scripts/ui2-sheet.mjs`, `scripts/int-sheet.mjs`, `scripts/story-sheet.mjs`, `scripts/story-clip.mjs`, `scripts/switcher-shots.mjs`. The light model's swap was checked on a strip of one frame per 0.5 s on the phone profile (`docs/evidence/speed/lite-strip.png`). Other AI models also critiqued screenshots of the Factory scene without seeing how it was built; their texts are not part of this repository.
- **A measured before and after for every performance claim.** `scripts/speed-profile.mjs` and `scripts/lighthouse.mjs` take the same measurement on the published version (`LH_DIST=<dir>`, a build of the old commit) and on the new one; the tables are in `docs/evidence/speed/` and `docs/evidence/final/`. Where a change made one number worse, it is in the table.
- **Publishing is one script**, `scripts/publish-site.sh`, followed by a check that the live files match the build.

What this does not prove: the logs of the agent sessions are not published, so the process description rests on the history, scripts and notes listed here.

## Architecture

```mermaid
flowchart LR
  A[index.html inline boot<br/>manifest, poster, early fetch] --> B[main.ts]
  B --> C[loader.ts<br/>product.json + light GLB + full GLB]
  B --> D[stage.ts<br/>renderer, HDRI, shadows]
  C --> E[rig.ts<br/>parts, explode, swapParts]
  E --> F[app modules on a typed bus<br/>cards, tour, story, configurator,<br/>quote, share, dims, embed, AR]
  D --> G[environment<br/>studio, hangar, factory]
  H[(public/products/id/<br/>model.glb + model-lite.glb + product.json)] --> C
  V[validate-product.mjs, make-lite.mjs<br/>prebuild] -.checks and builds.-> H
  S[story/ page<br/>src/story/] --> D
  S --> E
```

Folder map:

```
src/              viewer (main.ts, stage.ts, rig.ts, hotspots.ts, tour.ts, airflow.ts, waterFlow.ts, ...)
src/app/          feature modules on a typed event bus (bus.ts): configurator, quote, share, embed, switcher, peer, lod, ar, xr, environment, ...
src/story/        the scroll story page (scene, beats, text, embed snippet, message check)
story/            story/index.html and the host-page demo
public/products/  one folder per product + index.json; env/, poster/ shared assets
overview/         the sales page (separate Vite entry, no three.js)
scripts/          build, validate, optimise, measure, smoke and QA scripts; scripts/model/ is the model pipeline
assets-src/       Blender sources and the raw worker figure
docs/             ENGINEERING.md, REQUIREMENTS.md, ADDING-A-PRODUCT.md, REFERENCE.md, evidence/
t                 test entry point: fast | full | list
```

## Run it

```sh
npm ci                 # or npm install
npm run dev            # dev server
npm run build          # make light models, validate products, type check, build, print sizes, enforce the 250 kB JS budget
npm run preview        # serve dist/
./t fast               # tsc + build + six browser suites
./t list
```

`BASE_PATH=/some/sub-path/ npm run build` builds for a sub-path. A product opens with `?product=<id>`; the default is set in `public/products/index.json`. The URL hash carries the whole view state (`#hotspot=…&explode=60&view=xray&airflow=1&tour=3&env=hangar&cfg=m3b2f2&lang=tr`). The `product.json` field reference and the URL keys are in [docs/REFERENCE.md](docs/REFERENCE.md).

**Contact address of the sales page.** The `overview/` page needs an address for its "Request a demo" buttons. It is read at build time from the variable `VITE_CONTACT_EMAIL` (copy `.env.example` to `.env.local` and fill it in, or set it in the shell: `VITE_CONTACT_EMAIL=sales@your-domain.example npm run build`). Without it the page shows the placeholder `demo@example.com`, which is not a real mailbox. A quote request in the viewer itself goes to the `cta.href` of each `product.json`, not to this variable.

## Known limits

- **The full model arrives later than it would without the light model** on slow links (7.46 s on emulated Fast 3G, 6.65 s on the slow phone profile, measured on `53b6002`). The first live model is under 5 s on both profiles, on Fast 3G by only 0.2 s. All speed numbers are from emulated profiles on one desktop PC, not from real phones.
- **Real-phone AR is only partly verified.** On the Samsung A32 (`a89d8a7`) the WebXR session starts, the camera works, the hint shows and closing returns to the page. Placing the model on a real floor has not been confirmed, and the moved close button (it sat under Chrome's toolbar before) was seen and tapped in a real AR session on `68ee6b3`. iPad Safari opened and closed AR Quick Look on an earlier build. AR inside a cross-origin iframe and the Android Scene Viewer path are not verified (the Scene Viewer intent was removed after it closed on its own on the test phone).
- **Real devices were run on `86864ec`, not on `98946e5`; neither the iPad nor the A32 has run `98946e5`, and the iPad has not run `dc6ead6` either.** The A32 opened `c9f0006` and `dc6ead6` for the cold-start comparison only (page served from the PC over USB). What came after `86864ec`: the story outlines built ahead, the header, a sideways-phone fix and the language-fade fix. The new header (product chips under the title, centred Studio / Hangar switch) was not tried on the real iPad, only at iPad sizes in Playwright WebKit and Chromium; on the A32 the product switch was touch-checked both ways with it. The cold-start gains on the A32 are measured with the phone's shader cache not cleared, and the 8 s silence timeout of the worker fallback was not exercised in a test. All speed numbers for downloads are still from emulated profiles on a desktop PC; the frame rates on the two devices are real.
- **One unexplained black-and-white noise on the A32.** Once, in a Chrome process that had been open for a long time, reflections turned into black and white noise in every build. Restarting Chrome removed it; it could not be reproduced (30 reloads, 14 tabs, screen sleep).
- **Chrome on Android shows its own "Translate page?" bar** over the header for about 10 seconds when the phone and page languages differ. That is the browser, not the page.
- **Firefox and WebKit are slower at hover picking** (about 26 to 32 ms against under 25 ms in Chromium on a 244k-triangle model, measured on an earlier build). On `f217f2e` Firefox passes 307/307 and WebKit 429/430; the WebKit red is Safari's "preloaded font not used within a few seconds" console warning. Headless WebKit on Windows ran at about 18 fps in an earlier round, so three frame-rate checks are not loosened there. Firefox and the full WebKit suite were not repeated on `98946e5`.
- **One check of the scroll story was red once.** In the long final run a ray check ("each leader ends on a visible surface of the part it names") failed while the machine was loaded; two repeats right after were 64/64. The red log is kept in `docs/evidence/final/scroll.txt`. The repeat logs were not kept.
- **The soft product switch costs memory** (a second paused WebGL context), so it is off on low-memory devices and in embeds.
- **The 3D models are generic.** The turbofan is a third-party approximation, not the real engine; real-machine figures appear only as separate, sourced blocks. The pump is generic and shows no performance figures.
- **No backend.** Quote requests open the manufacturer's mail client or form; the demo button opens an inline note.
- The airflow and water flow are illustrations along computed paths, not CFD.
- The story arc of a product is code (`src/story/arc.ts`), not data: a new product gets a generic three-beat story until an arc is written for it.

## Licences and credits

- Code: MIT (`LICENSE`). three.js, gltf-transform, Vite: MIT.
- Fonts Inter, Barlow Condensed, JetBrains Mono: SIL OFL 1.1, bundled in `src/fonts/` with their licence texts.
- Turbofan model: "Roll Royce Trent XWB Engine" by hakai315 (https://sketchfab.com/hakai315), CC BY 4.0, modified (assembled, regrouped, re-materialed, optimised). Credit is in the corner line, About, `product.json` and the PNG export.
- Pump set model: original work generated by `scripts/model/build-pump-set.mjs`, MIT. No third-party asset.
- Scale figure of the Hangar and the Factory: "Construction Worker" by katelaruine (https://sketchfab.com/3d-models/construction-worker-9075b0deb11b40bca7f5ce8a8e7b63cb), CC BY 4.0 (http://creativecommons.org/licenses/by/4.0/), modified: one animation frame posed, rig dropped, recoloured, optimised (`scripts/bake-worker.mjs`).
- Ground equipment and room dressing in the Hangar and the Factory (airliners, stairs trucks, vehicles, tool chests, pegboards, standby pump, header, switchgear, workbench, sump, hoist): original work, generated in code (`src/app/hangar-parts/ground*.ts`, `src/app/factory-parts/dressing.ts`), MIT.
- Studio HDRI: "Studio Small 03", Poly Haven, CC0. Hangar and factory background props: nine Poly Haven CC0 models in `public/env/hangar-props.glb`, each credited by name and URL in `public/env/README.txt`. The rooms themselves, the aircraft nose, signs and wing are procedural, original work.
- The MIT licence covers the code and the original work only. Third-party models and images keep their own licences and credits as listed here and in `public/env/README.txt`; the screenshots and posters in `docs/media/`, `public/poster/`, `public/overview/` and `public/og.png` show those models and carry the same credits.
