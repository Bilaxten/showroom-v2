![Showroom v2: the turbofan in the viewer, X-ray with airflow](docs/media/hero-wide.webp)

# Showroom v2

A browser-based 3D product page for machine makers: a visitor turns a machine, takes it apart, looks inside it and asks for a quote, in English or Turkish.

**[Live demo](https://bilaxten.art/showroomv2/)** · [Sales page](https://bilaxten.art/showroomv2/overview/) · [Türkçe özet](README.tr.md) · Video, 30 s: [English](https://drive.google.com/open?id=1ToFwAI_dCTy6hhuM2d-mkUxCWBhOTqXo) · [Turkish](https://drive.google.com/open?id=1pMol7VSvk2VgxAcTumMrz8-hicwUHDOm)

Two machines are included, a turbofan engine and a pump set. The code is Vite, TypeScript and three.js, with no UI framework. A machine maker supplies one 3D model (GLB) and one `product.json`; the page, the tour, the part cards, the configurator and the language switch come from that data. The project was built with Claude Code; "How it was built" says how.

## What a visitor can do

<table>
<tr>
<td width="50%"><img src="docs/media/cell-explode.webp" alt="Turbofan taken apart"><br>Take it apart, part by part, along its own axes.</td>
<td width="50%"><img src="docs/media/cell-xray-flow.webp" alt="Pump in X-ray with the water path"><br>See inside: X-ray, cutaway, section cut, air and water flow.</td>
</tr>
<tr>
<td><img src="docs/media/cell-part-card.webp" alt="A part card with technical details"><br>Open a numbered point for a short card with sourced figures.</td>
<td><img src="docs/media/cell-configure.webp" alt="Pump configurator"><br>Configure the pump set: motor, baseplate, paint.</td>
</tr>
<tr>
<td><img src="docs/media/cell-quote-share.webp" alt="Share menu with a QR code"><br>Request a quote for that setup; share a link, QR code or PNG.</td>
<td><img src="docs/media/cell-phone.webp" alt="Phone layout"><br>Use it on a phone, with AR on supported phones; embed it in the maker's own site.</td>
</tr>
<tr>
<td><img src="docs/media/cell-hangar.webp" alt="The engine under a wing in the Hangar"><br>See the engine in a hangar, under a wing, next to a 1.8 m person.</td>
<td><img src="docs/media/cell-factory.webp" alt="The pump set connected to pipes in the Factory"><br>See the pump in a factory, connected to pipes.</td>
</tr>
</table>

A guided tour and a scroll story page (`story/`) tell the same product without clicking.

## How it was built

One person made the product and design decisions. Claude Code, Anthropic's coding agent, did the building under these rules:

```mermaid
flowchart TD
  A[Lead session plans packages] --> B[One worktree and branch per package]
  B --> C[Builder agent builds the whole package]
  C --> D[Lead reviews the result]
  D --> E[One test round, ./t fast]
  E --> F[Owner decides]
```

- **Planning in packages.** One lead session split the work into packages, wrote a brief for each and reviewed what came back. It made small changes itself and sent larger ones to agents.
- **Separate worktrees.** The packages `v2-speed`, `v2-flow`, `v2-factory`, `v2-ui2` and `v2-story` were built in parallel, each in its own git worktree and branch, and merged after their own checks. This repository holds published snapshots only, so those merges are not visible here ([EVIDENCE.md](docs/EVIDENCE.md), section 2).
- **Builders and a reviewer.** Each package went to a fresh builder agent with a written brief; finished agents were retired, not reused. Harder decisions went to a stronger model, routine edits to a faster one. The lead reviewed the results. Other AI models also critiqued screenshots of the Factory scene without seeing how it was built ([ENGINEERING.md](docs/ENGINEERING.md#46-critique-rounds)).
- **Tests once, at the end.** A package is built completely first, then `./t fast` runs once. The lead runs `./t full` once per round. Slow suites do not run after every small edit.
- **Looking at the output.** Visual changes are rendered by scripts and read as screenshots or frame strips (`scripts/*-sheet.mjs`, `scripts/story-clip.mjs`).
- **Publishing is one script**, `scripts/publish-site.sh`, followed by a check that the live files match the build.
- **What a person decided**, as the documents record it: that no loading text or spinner is shown while the full model arrives, that the wing appears only in the Hangar, that a 1.8 m person gives the scale, that 10 Mbit/s counts as a medium connection, that quote requests go to the maker's own mail or form with no backend, that every real-machine figure needs an official source, and that red test results are reported with their counts, not hidden.

What this does not prove: the logs of the agent sessions are not published. The description rests on the scripts, the commit messages and the notes in `docs/`.

## Checked before delivery

| Point | Command that shows it |
|---|---|
| A product file with a text missing in Turkish, or a node, material or source that does not exist, fails the build | `node scripts/validate-product.mjs pump-set` (also runs in `npm run build`) |
| The JavaScript of a first visit may not exceed 250 kB gzip; the build fails above it | `npm run build`, last line |
| Two test tiers: `fast` (type check, build, seven browser suites) and `full` (fast plus Lighthouse) | `./t list`, `./t fast` |
| The same suite runs in three browser engines, and was tried on a real Android phone and a real iPad | `BROWSER=firefox node scripts/smoke.mjs`, `BROWSER=webkit node scripts/smoke.mjs`; devices and dates in [EVIDENCE.md](docs/EVIDENCE.md#36-real-devices-build-86864ec-2026-12-21) |
| No label is clipped or split across lines, in English and Turkish, at 360, 390, 820 and 1280 px | `SMOKE_ONLY=fit node scripts/smoke.mjs` after `npm run build` |
| Each speed change has a before and after measurement, including the rows that got worse (the download tables are from an earlier build) | `node scripts/speed-profile.mjs --profiles desktop,medium,3g,phone --runs 3 --no-switch`; tables in [ENGINEERING.md](docs/ENGINEERING.md#1-speed) |
| Every third-party asset is listed with author and licence | `public/env/README.txt`, [Credits](#credits-and-licences) |

The last full round (2026-12-22, headless Chromium) ran on `360bb47`, two builds before the published one: 1,078 of 1,080 checks passed. The two reds were timing checks measured while other jobs loaded the PC; both passed when repeated alone. Since then only the load order and a few texts and pictures changed; the suites that touch each change were run again on it. Firefox and WebKit were last run in full on an earlier build. All hashes, dates and per-build numbers are in [docs/EVIDENCE.md](docs/EVIDENCE.md).

## Adding a product

A product is a folder, `public/products/<id>/`, with `model.glb` and `product.json`. No code change is needed to load, tour, explode or switch to it.

1. Prepare the model: one glTF node per part that moves, with the node origin on its axis.
2. Optimise it: `node scripts/optimize-model.mjs raw.glb my-product`
3. Copy the closest `product.json` (`public/products/placeholder/` is the smallest) and fill in parts, points, animations and tour. Every text needs `en` and `tr`.
4. List it in `public/products/index.json`; with two or more products the switcher appears by itself.
5. Validate and build: `node scripts/validate-product.mjs my-product`, then `npm run build`.

Details, optional blocks and what is not yet data: [docs/ADDING-A-PRODUCT.md](docs/ADDING-A-PRODUCT.md). The full procedure was not run on a third product; the pump set is the working proof.

## Run it

Built with Node 26. The browser suites need Playwright's browsers once (`npx playwright install`), and `./t` needs a bash shell.

```sh
npm ci
npm run dev        # dev server
npm run build      # light models, product validation, type check, build, 250 kB budget
npm run preview    # serve dist/
./t fast           # type check, build, seven browser suites
```

The sales page (`overview/`) reads its contact address from `VITE_CONTACT_EMAIL` at build time (copy `.env.example` to `.env.local`). Without it the page shows `demo@example.com`, which is not a real mailbox. `BASE_PATH=/sub-path/ npm run build` builds for a sub-path. Keys, URL hash and the `product.json` fields: [docs/REFERENCE.md](docs/REFERENCE.md).

## Known limits

- **AR on a real floor is not confirmed.** On an Android phone the AR session starts, the camera works and closing returns to the page; placing the model on a real floor was not seen. AR inside an embedded frame is not verified.
- **Touch runs are from an earlier build.** The full touch runs on an Android phone and an iPad were done on an earlier build ([EVIDENCE.md](docs/EVIDENCE.md#36-real-devices-build-86864ec-2026-12-21)). On the published one only the load time was measured on real devices: the first 3D view appears after 0.7 s on a MacBook and 2.3 s on the slowest phone, a Samsung A32 (medians in Chrome, first visit; [all devices](docs/EVIDENCE.md#39-load-order-360bb47-against-d3a3766-2026-12-22)).
- **The slow-network numbers are emulated**, on one desktop PC, and were measured on an earlier build, not the published one. There the first live model appeared in under 5 s on every profile tried, on Fast 3G by only 0.2 s. The full model arrives later than it would without the light first model. Load times of the published build: [EVIDENCE.md](docs/EVIDENCE.md#39-load-order-360bb47-against-d3a3766-2026-12-22).
- **The 3D models are generic.** The turbofan is our own approximation from public pictures and a public model, not the real engine; real-machine figures appear only as separate, sourced blocks. Airflow and water flow are drawn along computed paths, not simulated.
- **No backend.** A quote request opens the maker's mail client or form; in the live demo, which has no maker behind it, it opens a short note instead.

The complete list is in [ENGINEERING.md](docs/ENGINEERING.md#5-known-limits).

## Credits and licences

- Code: MIT (`LICENSE`). three.js, gltf-transform and Vite: MIT.
- Fonts: [Inter](https://github.com/rsms/inter), [Barlow Condensed](https://github.com/jpt/barlow) and [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono), each by its project authors, SIL OFL 1.1, bundled in `src/fonts/` with their licence texts.
- Turbofan model: "Roll Royce Trent XWB Engine" by hakai315 ([Sketchfab](https://sketchfab.com/3d-models/roll-royce-trent-xwb-engine-f9bf20b45f64400a98d2d5ec7ec2bfce)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified: our own rebuild, generated from code (`scripts/model/turbofan/`) after the proportions of that model. The title is as published; the engine is the Rolls-Royce Trent XWB. This project is not affiliated with Rolls-Royce. The credit is in the corner line, About, `product.json` and the PNG export.
- Pump set model: original work, generated by `scripts/model/build-pump-set.mjs`, MIT.
- Scale figure in the Hangar and the Factory: "Construction Worker" by katelaruine ([Sketchfab](https://sketchfab.com/3d-models/construction-worker-9075b0deb11b40bca7f5ce8a8e7b63cb)), [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/), modified: one pose baked, rig dropped, recoloured, optimised (`scripts/bake-worker.mjs`).
- Studio light: made in code (`src/studioEnv.ts`), no downloaded image. Nine Poly Haven CC0 models in `public/env/hangar-props.glb`, each credited by name and URL in `public/env/README.txt`.
- The ground equipment and room dressing of the Hangar and the Factory, and the rooms themselves, are original work generated in code (MIT), apart from the Poly Haven models above.
- Draco and Basis Universal decoders are copied from three.js into `public/vendor/` at build time (git-ignored) and fetched only if a model needs them; the shipped models use neither. Draco (Google) and Basis Universal (Binomial) are under Apache-2.0. The meshopt decoder is part of meshoptimizer by Arseny Kapoulkine, MIT, taken from the three.js examples.
- The MIT licence covers the code and the original work only. Third-party models and images keep their own licences; the screenshots and posters in `docs/media/`, `public/poster/`, `public/overview/` and `public/og.png` show those models and carry the same credits.

## Documents

| File | Contents |
|---|---|
| [docs/ENGINEERING.md](docs/ENGINEERING.md) | Speed, visual quality, sales features, quality operations, known limits |
| [docs/EVIDENCE.md](docs/EVIDENCE.md) | Every build hash, dated test round and per-build number; logs in `docs/evidence/` |
| [docs/REFERENCE.md](docs/REFERENCE.md) | Keys, URL hash, `product.json` fields, AR, embed, deployment |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | The ten project requirements, each with its proof |
| [docs/ADDING-A-PRODUCT.md](docs/ADDING-A-PRODUCT.md) | Adding a product, step by step |
