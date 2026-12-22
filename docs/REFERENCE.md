# Reference

Detailed reference for the viewer, written for version 1 and extended for version 2. It describes the code of this repository. The overview is in the [README](../README.md), builds and test results are in [EVIDENCE.md](EVIDENCE.md), measurements and the reasoning behind them are in [ENGINEERING.md](ENGINEERING.md), and the steps for a new product are in [ADDING-A-PRODUCT.md](ADDING-A-PRODUCT.md).

## Run

```sh
npm ci                 # or npm install
npm run dev            # dev server (makes the light models first)
npm run build          # light models, product validation, type check, build, sizes, 250 kB JavaScript budget
npm run preview        # serve dist/
./t fast               # type check + build + seven fast browser suites (screenshots in test-results/)
./t full               # fast + Lighthouse mobile
./t list
npm run og             # re-render public/og.png from the built site, then: python scripts/og-shrink.py
BROWSER=firefox SMOKE_ONLY=desktop node scripts/smoke.mjs   # desktop checks in Playwright Firefox; run `npm run build` first
node scripts/smoke-cards.mjs   # opens every information card and holds it (not part of ./t); run `npm run build` first
```

`BASE_PATH=/some/sub-path/ npm run build` builds for a sub-path (default `./`, which works anywhere). Pick a product with `?product=<id>`; the default is in `public/products/index.json`. `VITE_CONTACT_EMAIL` sets the address of the sales page (see [Sales page](#sales-page-overview)).

## Using the site

A loader with a real progress bar hands over to an intro (the site is the product: headline, value line, the sample product, and one **Inspect** button; no tour starts by itself). The tour walks the information points in order: camera glide, explode amount and x-ray per step, a counter ("2 / 6"), previous/next, arrow keys and a progress line. Any drag or scroll on the model pauses it into free mode and offers **Resume**.

| Key | Action |
|---|---|
| `E` | explode / assemble (the Explode all / Assemble button beside the slider plays the same full motion) |
| `V` | cycle the view: Normal, X-ray, Casing off |
| `A` | airflow layer on / off |
| `Space` | play / pause part motion |
| `R` | reset view |
| `T` | start the guided tour (story chapter, then the parts); while it runs: end it |
| `Left` `Right` | previous / next step during the tour |
| arrows, `+` `-` | with the 3D view focused: turn and tilt the model, zoom |
| `M` | dimension lines on / off |
| `G` | operating regime and section controls |
| `H` (turbofan), `F` (pump set) | Studio / Hangar, Studio / Factory |
| `P` | save the view as PNG |
| `?` | help popover (controls, keys, mouse, touch; each section is its own `<section data-help>` in `index.html`, delete one to drop it) |
| `Shift` + drag, right-drag | pan (two fingers on a phone); the target stays inside the model's bounds |
| `Esc` | close popover, About, tour, callout or sheet |

Clicking a part that the pointer has highlighted on the model focuses its category (the same as the category's row in the parts list); double-click focuses the part itself. The accent is a two-tone dark green: `--accent` `#2a8c5a` (line tone: hotspot dots, leader lines, outline, underlines, focus rings, accent text) and `--accent-fill` `#145234` (fill tone: tour progress, slider fill, loader bar; `--accent-ink` `#f4f7f5` for text on it). The airflow data colours (cool blue, hot orange) are separate and unchanged. The highlight is an accent tint plus a constant-width outline on the part, with everything else dimmed to 40 %: no glow, no post pass. The language switch (also on the intro screen) fades the text out and back in around the swap.

The camera frames the model's exact bounding box for any aspect ratio and for the space the UI leaves free, refits while parts explode, and keeps every part far enough away that none can fill the screen.

## URL hash

`#hotspot=<id>&explode=60&view=casingoff&airflow=1&tour=3&env=hangar&cfg=m3b2f2&lang=tr` restores a hotspot, the view mode, the airflow layer, an explode amount (0-100), a tour step (1-based), the environment (`studio`, `hangar`, `factory`), the configuration code and the language. `section=<0-100>`, `regime=<idle|cruise|takeoff>` and `dims=1` restore the section cut, the operating regime and the dimension lines. Copy link also adds `cam`, the camera position. The hash updates as you use the page, so any state is a shareable link.

**Graphics tier:** `?gpu=light` or `?gpu=full` (in the query, not the hash) forces the light or the full tier, see [Light tier](#light-tier-weak-phone-gpus).

**Film mode** (for screen recordings): `?film=1` hides the model-credit corner line (the licence stays in About and here) and switches off hover highlight and hover labels on parts, clicks work as usual; add `&noautoexplode=1` so opening a hotspot does not explode or assemble the model by itself (an explicit `explode=` in the hash still applies).

## product.json

Text fields (`L` below) are `{ "en": "...", "tr": "..." }`; the validator asks for both languages. Vectors are `[x, y, z]` in model units.

| Field | Meaning |
|---|---|
| `brand` | `{ "name": string }`. Maker name, shown above the product name and on the loader. |
| `title`, `tagline` | `L`. Product name and the one-line value statement shown on the intro. |
| `model` | `{ "src": "model.glb" }` (relative to the product folder) or `{ "procedural": "placeholder-gearbox" }`. |
| `credit` | `{ "text": L, "url"?: string, "title"?, "author"?, "license"?: { name, url }, "modified"?: L, "titleNote"?: L, "environment"?: ... }` (`environment` credits the third-party assets of a room). With `title`, `author` and `license` the header shows `"<title>" by <author> · <licence>` (TR `"<title>" — <author> · <licence>`) under the title, the title linked to `url` and the licence to its page; with only `author` and `license` it shows "Model by <author> · <licence>" and the About modal the full credit with the source link and the modified note; always fill in author and licence. |
| `camera` | `position`, `target`, `fov?`, `minDistance?`, `maxDistance?`. Start view. |
| `explode` | `{ "duration"?: s, "stagger"?: s }`. Defaults 1.4 s and 0.06 s per order step. |
| `parts[]` | `id`, `node` (glTF node name), `name` L, `ghost?` (true for housing-like parts: faded in x-ray), `casing?` (true for the outer casing: removed completely in the "casing off" view; inner shells that give a part its shape are not casing), `explode?`: `{ "axis": vec, "distance": units, "order": n }`. Parts move along `axis` by `distance`, staggered by `order` (lowest first; reassembly keeps the same order). The node origin is the pivot, so set pivots in the DCC tool. |
| `hotspots[]` | `id`, `part`, `anchor?` (point in the part's local space, default: centre of its bounding box) or `worldAnchor?` (fixed point), `title` L, `body` L, `view?` `{ position, target }` camera view, authored for the assembled model, `explode?` (0-100, set when opened from a dot or the parts list), `viewMode?` (`normal`, `xray` or `casingoff` when it opens; the older `ghost` boolean still works), `children?` (part ids listed as indented sub-items under this hotspot's category in the parts list; parts that no hotspot or category lists appear as plain items). The numbers on the dots and in the parts list are the array order. The view follows the part when it explodes and backs off until the part fits; at explode > 35 % the whole stack is framed instead. |
| `categories[]` | Optional `{ id, n, name L, hotspot }`: the numbered rows of the parts list in order. A part joins one with `category: n`; clicking the row opens `hotspot`. Without `categories` the hotspots are the rows and `children` the sub-items. |
| `tour[]` | Optional steps `{ hotspot, explode?, viewMode?, highlight?, time?, then? }` (`ghost` is still read); default is every hotspot in order. `highlight` lists the part ids to light, `time` scales the part animations for the step, `then` `{ delay?, explode?, spool?, time? }` is a second beat a moment after the camera has arrived (slide the parts out, switch the spool colours on). |
| part view fields | `fade` `{ xray?, casingoff? }` (opacity in that view, overrides `ghost` / `casing`), `tint` (hex a shell takes on in x-ray and casing off), `spool` (`lp` blue, `hp` orange, `static` for the spool colour overlay), `overlayFade` (opacity of a static part while the overlay is on), `unlisted` (kept out of the parts list). |
| `start` | How the viewer opens on Inspect (and under a deep link, before the link's own keys): `{ "view"?: "normal" \| "xray" \| "casingoff", "play"?: bool }`. Explode always starts at 0 and the tour off; the airflow layer follows `airflow.default`; the language is the one chosen on the intro. The URL hash only stores a view or airflow state that differs from this start state. |
| `flow` | Optional: what the Airflow / Water flow toggle (button, `A`, `#airflow=1`, legend) shows. `{ "kind": "air" \| "water", "label"?: L, "colors"?, "legend"?, "speedBy"? }`. `air` draws `airflow` (below); `water` builds streamlines through a pump from the loaded model (`src/waterFlow.ts`: it needs parts `suction_flange` and `discharge_flange`, and measures the shaft height, impeller position and scale from them): in Normal only outside the casing (the pipe stubs at the flanges), in X-ray and casing off through the impeller and volute too, hidden while exploded. `colors` `{ suction, discharge }`, `legend` swatches (`Suction / Discharge`), `speedBy` `{ option, factors }` scales the speed by the picked configurator choice (the motor size) and the Run toggle stops it. |
| `airflow` | Optional airflow overlay (the Airflow button, `A`, `#airflow=1`; lazy-loaded on first use). `colors` (named hex), `streams[]` (`id`, `rings` x `perRing` lines, `stations` `[x, innerRadius, outerRadius, swirl?]` along +X, colour `ramp` `[x, colour]`, `overlay` (draw over parts in x-ray / casing off), `follow` `[x, part]` so lines stretch with an exploded model, `speed`, `pace` `[x, factor]` local flow speed along the engine: dashes stretch and run faster where it is above 1), `plume` (hot jet: radius profile, `hot` / `cool` colours, `alpha`, `follow`, `haze` radius and strength), `steps[]` (per hotspot: `emphasis` per stream id and `plume`, `focus` x range that stays bright; applied for any opened information point) and `legend[]` (colour + label). Tour steps can set `airflow: true`. It is an illustration along computed paths, not a simulation, with no afterburner (this is a civil high-bypass engine): thin lines with light travelling along them, a soft hot core jet and a faint heat haze. The haze (a small copy of the frame, drawn back distorted) is off on coarse-pointer or software GPUs and with reduced motion; a frame-time guard drops the haze first and then lines. Without `airflow` the button is not shown. |
| `about` | Optional content of the About modal's sample section: `what`, `how` as L, `performance[]` rows `{ label, value? or live: "triangles" \| "firstRender" }`, `stack[]` strings. |
| `animations[]` | `id`, `node` (any node, parts or their children), `type` `rotate` or `translate`, `axis`, `speed` (rad/s; for translate the oscillation speed), `amount?` (translate amplitude). All run together from the "Run motion" button. |
| `configurator` | Optional options a visitor can pick (motor size, baseplate, paint): see "Configurator data" under the second product. |
| `dimensions.items[].basis` | `real` (default: a figure of the real machine, official source required) or `model` (the nominal size of the 3D model, `source` points at the product's own page). |
| `specs[]` | Optional technical details shown on the cards, see [Information cards](#information-cards-specs-and-the-control-dock). |

Hotspots dim to 35 % when the model hides them and close their callout after half a second of being hidden (not during the tour). The X-ray view (V) fades `ghost` parts to 20 % opacity (depth write off); "casing off" (the view button, `V`, or `#view=casingoff`) fades the `casing` parts out and hides them. The two views are exclusive. Faded or hidden parts no longer hide hotspots. Hotspot dots and leader lines of spinning parts (a rotate animation on the part node) stay fixed while it spins and still follow the part when it explodes. The open callout always sits above the dots; a dot that would show through it is hidden.

UI strings (buttons, panel headings) live in `src/i18n.ts`.

## The turbofan model

The turbofan is our own rebuild, generated from code after the proportions of the CC BY 4.0 Sketchfab model "Roll Royce Trent XWB Engine" by hakai315. The credit stays in the header, in About and in `product.json` (`credit`), with "modified: own rebuild after the proportions of that model". The layout follows the Trent XWB-84 (22 fan blades, three shafts, 20 fuel nozzles; 1 unit = 0.761 m, so the fan is 3.00 m); radii and stage positions are read off published cutaway pictures, not Rolls-Royce data.

```sh
node scripts/model/make-turbofan.mjs      # writes model.glb and engine-geometry.json
node scripts/make-lite.mjs turbofan       # the light model, from the same definition
node scripts/build-ar.mjs turbofan        # the AR files
```

- `scripts/model/turbofan/` holds the one definition: `engine.mjs` (every wall is an outer line and a thickness, every rotor a disc with blades, every pipe a path), `kit.mjs` (geometry), `materials.mjs`, `document.mjs` (glTF).
- A piece that repeats round the axis (a blade, a bolt) is stored once; `src/rings.ts` writes the copies out at load, `scripts/model/rings.mjs` does the same for tools.
- With the repeated pieces written out, the full model has about 426,000 triangles and the light one about 76,000; the files store each repeated piece once.
- Section faces are coloured (static shells brick red; low-, intermediate- and high-pressure shafts blue, teal and gold) and built by `src/look/cut.ts`. Surfaces are computed from position in the shader (`src/look/surface.ts`): the model has no textures.
- The two doors of the core cowl swing open when the engine is exploded.

Check the result with `node scripts/model/render.mjs <model.glb> <out-dir>`.

Engine space: axis along +X through the origin (inlet at -X), radius = sqrt(y^2 + z^2); every part group node sits at the origin, so rotating a group about X spins it on the axis, and explode moves it along X.

## Second product: centrifugal pump set (`?product=pump-set`)

`public/products/pump-set/` is a generic end-suction centrifugal pump driven by an electric motor on a baseplate: 15 parts, explode, x-ray (the casing, the bracket and the guard fade), casing off, information cards, a guided tour, a story, dimension lines and a configuration. The turbofan stays the default product; the pump set opens with `?product=pump-set` (the existing product.json path, no engine change was needed for that). A product switcher and a live configurator sit on top of it.

**Switcher.** `public/products/index.json` lists the products (`{default, products:[{id,title,short}]}`); the switcher shows only with two or more. In the viewer the title is plain text (the page heading) and the same chips as on the intro sit under it, the current product marked (up to 3 products, every size including a portrait phone, one tap switches); from 4 products on, and on a phone held sideways, a bordered "Change product" button beside the title opens a short menu instead (the Parts / Configure panel steps down while it is open); intro: chips under the sample product name. A switch is soft once the other product's hidden copy is ready (`src/app/peer.ts`: a paused same-origin iframe with a fully built second viewer, shown with a short crossfade); before that, on Data Saver or 2g, below 4 GB of device memory and in embeds it is a reload to `?product=<id>` (the default product leaves the param out, so old links keep working) that keeps the language and the view mode. Environment tabs exist only for products that define environments.

**Configurator.** A "Parts | Configure" tab pair in the left panel (desktop, iPad) and a Configure tab of the bottom sheet (phone, only for a configurable product) offers a segmented choice per option (Motor, Base, Finish). A change swaps the nodes live (`Rig.swapPart`), keeping camera, explode state and selection, updates the dimensions and the `cfg` hash (defaults omitted; old `#cfg=` links restore), shows a one-line summary and puts the summary and code into the quote request ("Request a quote for this setup" at the foot of the pane; the header and the part card say "Request a quote"; "Reset" returns to the default). The IEC frame note shows on a phone too. Choices may carry `short` names and a `dimensions` override.

**Per-product labels.** `product.json` `ui` (engineBtn, engineControls, play, pause, storyTitle, storyInvite, introLine, seeInsideTip, aboutWhat; each en/tr) replaces the turbofan-only wording.

**Model and licence.** The model is original work: `scripts/model/build-pump-set.mjs` generates it from code (metres, +Y up, shaft along +X at 0.30 m, floor at y = 0, one node per part) and `node scripts/optimize-model.mjs <raw.glb> pump-set` welds, meshopt-compresses and webp-compresses it. The look is PBR: clear-coated semi-gloss paint (default a sober dark blue; green and grey are configurator options), cast iron, machined steel, bronze, black rubber, an alpha-tested perforated coupling guard and a generic nameplate; every edge is chamfered so highlights catch. The two small textures (the guard perforation and the nameplate) are generated by the script itself, no image files are stored. Every piece is a closed solid with its real wall thickness, so a section shows the castings as walls (`src/look/section.ts`); the surfaces of the finished look come from `src/look/pump.ts`. The baseplate is a fabricated channel-steel frame with decks, grout holes, anchor lugs and rubber feet. Explode runs along the shaft axis: the baseplate stays, the motor goes back, coupling and guard lift a little, bearing bracket, cover, shaft, impeller and casing go forward in order, the flanges go out along the pipe axes. It is not based on a third-party model or on a specific manufacturer's product, and it is released under the project licence (MIT); the credit ("Procedurally generated model · MIT", also in Turkish) is the free-text `credit.text` in `product.json` (header line, About) and here. No third-party asset ships with it. A search for a downloadable model with a commercial-use licence and separable parts found none that could be used (single fused meshes, no licence, non-commercial licence, an account or a bulk-download gate).

```sh
node scripts/model/build-pump-set.mjs <raw-out.glb>
node scripts/optimize-model.mjs <raw-out.glb> pump-set
node scripts/validate-product.mjs pump-set     # product.json against the GLB: nodes, variants, materials
node scripts/model/inspect-glb.mjs public/products/pump-set/model.glb
node scripts/product2-shots.mjs <outDir>       # desktop and phone shots, every option, console errors
node scripts/pump-art-shots.mjs <outDir> [--before <dir>]   # art-pass shots, turbofan next to the pump, contact sheet
node scripts/smoke-product2.mjs                # part of ./t fast
```

Copy rule: the texts describe the machine type in general terms and state no performance figures. The only numbers are counted or measured in the model itself (vanes, bolts, the model's nominal size, `basis: "model"` on a dimension).

### Configurator data

`product.json` `configurator` (types `ConfiguratorDef` in `src/types.ts`, code `src/app/configurator.ts`) describes the options a visitor can pick.

```jsonc
"configurator": {
  "note": { "en": "...", "tr": "..." },
  "options": [
    { "id": "motor", "code": "m", "label": {...}, "default": "m2",
      "choices": [
        { "id": "m1", "code": "1", "label": {...}, "detail": {...},
          "nodes": { "motor": "motor__m1", "fan_cover": "fan_cover__m1", "terminal_box": "terminal_box__m1" } }, ... ] },
    { "id": "base", "code": "b", "default": "b1", "choices": [ { "id": "b2", "code": "2", "nodes": { "base_frame": "base_frame__b2" } }, ... ] },
    { "id": "finish", "code": "f", "default": "blue", "target": "paint_blue",
      "choices": [ { "id": "green", "code": "2", "label": {...}, "color": "#1d7a4e", "variant": "finish-green" }, ... ] }
  ]
}
```

| Field | Meaning |
|---|---|
| option `id`, `code`, `label`, `default` | `code` is one lowercase letter (unique), `default` a choice id. |
| choice `id`, `code`, `label`, `detail?` | `code` is one character `a-z` or `0-9` (unique inside the option). `label` and `detail` are `{ en, tr }`, ready for a picker. |
| choice `nodes` | Mesh swap: part id to glTF node name. The part follows the picked node, the nodes of the other choices are removed from the scene. Each variant is a real node in the GLB (`motor__m1`, `fan_cover__m1`, `base_frame__b2`, ...), so explode, bounds, cards and camera framing only ever see the chosen configuration. |
| option `target`, choice `color`, `variant` | Paint: the glTF material `target` (`paint_blue`, and the materials named `paint_blue_...`) is recoloured with `color`. The GLB also carries the same finishes as standard `KHR_materials_variants` (`finish-blue`, `finish-green`, `finish-grey`), named by `variant`, so any glTF viewer (and Blender) can switch them. `validate-product.mjs` checks every node, material and variant name against the GLB. |

The options of the pump set: motor size (5.5 / 7.5 / 11 kW, IEC frames 132S / 132M / 160M, 4-pole; each frame has its own body, fan cover and terminal box), baseplate (open steel baseplate or skid with a drip tray) and paint (blue, green, grey). 3 x 2 x 3 = 18 configurations. The option labels are illustrative, not a catalogue or a price list.

**Configuration code** (URL hash `#cfg=`): each option contributes its code letter and the choice code, in option order, `m3b2f2` = 11 kW motor, skid, green. Options at their default are left out (`#cfg=m3` is a 11 kW motor with the default baseplate and paint) and the default configuration has no `cfg` at all. `parseConfig` ignores unknown pairs, so a stale link opens the default. `url.ts` keeps `cfg` in the hash while the viewer is used, so the configuration is part of every shared link.

API for a picker (`src/app/configurator.ts`): `parseConfig(def, code)` returns the choice id per option, `configCode(def, choices, full?)` the code, `applyConfiguration(root, product, code)` applies it (called once in `main.ts` after the model loads and before the rig is built; the result is `app.config = { choices, code }`). Changing a choice later: the configure tab swaps the nodes live (`Rig.swapPart`, keeping camera, explode amount and selection) and writes the new `#cfg=`; a stale link opens the default.
## Optimise script

`scripts/optimize-model.mjs <raw.glb> <product-id> [options]` uses gltf-transform: dedup, weld, prune, optional simplify, texture resize and WebP, then Meshopt (or Draco) compression. It keeps the node hierarchy. Options: `--simplify 0.5` (keep a fraction of triangles), `--simplify-map rules.json` (per-mesh ratio and error by mesh-name regex; unmatched meshes stay untouched), `--compress meshopt|draco|none`, `--texture-size 2048`, `--texture-format webp|ktx2|none` (ktx2 needs `toktx` from KTX-Software), `--out file`.

## Information cards, specs and the control dock

- **Card** (`src/app/cards.ts`, `src/hotspots.ts`): on desktop it is docked at the right edge, the framing keeps the model out of that strip; on phones it is the sheet's Info tab (the sheet, with its tabs, is at most about 35 % of the window height). Arrows in the card and the left / right keys step through the information points (wrapping around; during the tour they step the tour).
- **`specs`** in `product.json`: `{ key, value, unit?, note?, source, sourceLabel?, hotspot?, group? }`, shown as technical details on the card. `hotspot` puts the line on that card only; `group: "real"` puts it in the block of figures of the real machine. Every line needs a `source` URL (the build fails without one). The turbofan shows what is counted in its own model and, separately and sourced, figures of the real Trent XWB-84. The pump set states no performance figures.
- **`cta`**: `{ label, href }`. An `http(s)` href opens in a new tab, `mailto:` opens the mail client. An href that starts with `#` (the demo setting) opens an inline note instead: in a real deployment the button goes to the manufacturer's sales contact set here.
- **Copy link**: copies the page address with the URL hash state (open point, explode, view, language).
- **Dock buttons**: a module adds its button to the control bar with `app.dock.add({ id, icon, label: { en, tr }, key?, order?, onClick })` (`src/app/dock.ts`). `icon` is the inner markup of a 24x24 stroke icon. Built-in buttons sit at order 10-50 (Play, View, Airflow, Reset, Tour); the default 100 puts yours after them. On phones the dock shows icons only, 44 px each, and scrolls sideways beyond about seven buttons. Install the module after the `app.cards = installCards(app)` line in `src/main.ts`; `app.dock.setPressed(id, on)` and `setHidden(id, hidden)` drive the state.

## Viewer features added in version 2

- **Story chapter** ("How thrust is made", the first stop of the guided tour; there is no separate Story button): six timed steps (inlet, bypass, compressor, combustor, turbine, thrust) with camera, explode amount, view mode, section cut and operating regime per step. It stays in the room the visitor chose; Next after the last step goes on to the parts (Prev comes back); Esc, a drag or End ends the tour and restores what the visitor had. `#tour=0` is the story chapter, `#tour=N` the N-th part. The pump set has its own five steps.
- **Operating regimes** (Idle, Cruise, Takeoff) scale fan and spool rotation, airflow speed (idle 0.3, cruise 1.5, takeoff 4.2, easing between them; the core runs 1.3x the bypass and speeds up through the nozzle; the streaks lengthen with speed) and density, and tint the hot section only at Takeoff. Factors, not figures: the model is generic, so no rpm or thrust numbers are shown.
- **Section cut**: a slider moves a clipping plane along the engine axis through the model, the airflow layer and the explode view (`#section=55`). Cut walls show coloured faces (turbofan, `src/look/cut.ts`) or flat faces computed per frame (pump, `src/look/section.ts`); a fan or compressor blade is taken away whole, never sliced.
- **Studio and hangar environments**: the light of the studio and of both rooms is made in code (`src/studioEnv.ts`), nothing is downloaded for it. The key light casts a real shadow. The header control (`H`, a dock button on phones) switches between Studio and Hangar (`#env=hangar`; an older `#env=wing` link opens the hangar).
  - The **Hangar** hangs the engine from a pylon under a swept wing on an aircraft body on wheels (`src/app/hangar-parts/wing.ts`), in a maintenance hangar with a painted floor, a large door and ground equipment (`ground*.ts`, procedural, plus nine Poly Haven CC0 models in `public/env/hangar-props.glb`). A 1.8 m worker gives the scale.
  - Entering the Hangar parks the engine: airflow off and rotor still. Leaving restores what you had; a link with `airflow=` wins.
  - Without its cowls the engine hangs on two mounts; exploded, it rests on a floor stand (`cradle.ts`). The wing and pylon give way only while the engine is exploded; the room, the worker and the contact shadow stay in every view.
  - The camera stays in a measured range with a soft edge (`range.ts`, measured by `scripts/room-range.mjs`), and things between the camera and an exploded machine fade out (`clear.ts`).
  - Both rooms are built in small steps after the full model is in, with the textures painted in a Web Worker (`src/app/room-paint/`). On Data Saver, 2g, or an embed without the room switch, a room loads on the first click. The worker figure is CC BY 4.0, credited in `public/env/README.txt` and `product.json` `credit.environment`.
  - `product.json` lists a room under `environments` (label, camera poses, for the hangar `stand`); a product without it shows no button.
  - The pump set has **Studio / Factory** (`#env=factory`, key `F`): a pump room (`src/app/factory.ts`, `src/app/factory-parts/`) with the pump on a plinth, a standby pump in the second bay (the duty pump's light model), a common discharge header, valves, gauges, a stop station and a drain channel. The pipes meet the pump's real flanges: `environments[].factory.ports` is read from the model and checked against it by `scripts/smoke-product2.mjs`.
- **UI refinement** (`src/ui2.css`, `src/i18n2.ts`, `src/app/quote.ts`, `src/app/viewmode.ts`, `src/app/credit.ts`):
  - *Request a quote*: one filled accent button in the header (desktop and iPad; in the sheet and the card on a phone). It opens a short note that carries the product, the selected part and the view link (hash state). A real `cta.href` (`mailto:` gets subject and body, an http link gets `product`, `part`, `view` query parameters) is pre-filled the same way; `#` stays a demo note. No backend.
  - *Phone*: a selection (hotspot tap, model tap, list row) opens the bottom sheet to a peek of about a third of the window (name, two lines, the request button; the handle or a drag takes it to full, a flick down closes it) and hides the other hotspots. The dock has five labelled buttons (Explode, View, Tour, Dims, More); Explode and View swap the row in place (a full-width 0-100 % scrub, a three-way view control, each with Done); More holds the rest and the language. The header shows the quote request (short word), Share and Help & about (About is the first item of that menu); Embed is in Share. The part card shows name, two lines and the request; the figures and sources sit under "Technical details". Share is a bottom sheet without a QR code (the QR stays on desktop). Hotspot dots are kept off the screen edges.
  - *Labels*: navigation, tabs and control labels use the sans face at 13 px or more (4.5:1 or better); mono stays on numbers and codes. Hotspots show their name on hover and keyboard focus (`data-name`) with a visible focus ring; the parts-list rows are native buttons in the tab order.
  - *Help* branches on `(pointer: coarse)`: touch gestures first, mouse-only rows hidden. The bottom hint ("Drag to rotate · Tap a numbered point", one line) fades after 3 s or the first drag or zoom and stays away (`localStorage` `showroom.hint.done`). The one-time "See inside" pulse is remembered the same way (`showroom.inside.pulsed`).
- **Dimensions** (`src/app/dimensions.ts`, `M`, `#dims=1`): engineering-style dimension lines (extension lines, arrowheads, a label at mid-span) drawn in screen space over the model. They come from `dimensions` in `product.json`: per dimension two anchor points in the model's scene space plus an offset for the line, and the REAL machine's figure with an official source URL and the quoted passage (the build accepts only rolls-royce.com or easa.europa.eu). The 3D model is generic and not built to the Trent XWB scale, so each line spans the matching model feature and states the real value (overall length 4.483 m / 176.5 in, fan diameter 3.00 m / 118 in; EASA TCDS E.111); a caption says so and links the source. Off by default; labels slide along their line to stay clear of the dots, panels and each other; the lines are hidden while the model is exploded and during the story. The button shows pressed only while lines are drawn: pressing it on an exploded model closes the model with the Explode animation and then shows them, and if no line fits the view the camera eases back to the default framing. The toggle is a labelled button in the main bar (Dimensions; "Dims" on a phone, `M`, which also works while the Explode slider has focus); labels are in metres (inches in the tooltip) and avoid the dots, panels and each other; in an embed, `tools=dims` adds it.
- **Phone layout**: one 44 px dock row, docked information cards with previous / next, model facts counted in the 3D model, an optional call to action, copy link.
- **Dock**: all controls live in the control bar; the engine row (regimes and section, `G`) expands above it like the phone explode slider, so there is no floating card.

- **Embed mode and configurator**: `?embed=1` (or `#embed=1`) gives a chrome-light viewer for an iframe: no title block, parts list, sheet, intro, hotspot dots or hints; a compact icon bar; works from 375 x 600 up. The model credit line stays (CC BY 4.0). Parameters (query or hash, the hash wins; unknown or invalid values are ignored, only checked values ever reach the DOM or CSS): `lang=en|tr`, `accent=<hex>` (3 or 6 digits, `#` optional), `env=studio|hangar|factory`, `airflow=0|1`, `view=normal|xray|casingoff`, `tools=<csv of explode,play,view,airflow,reset,tour,env,engine,story,dims,png,ar,lang,about,help>` (default `explode,view,airflow,reset,tour,png`), `story=1` (start the story), `bg=transparent`. The header's Embed / Göm button opens a configurator (lazy chunk) with a live preview iframe and a copy-ready `<iframe>` snippet (`src/app/embed.ts`, `embedConfig.ts`).
- **Save view as PNG** (`P`; a header button, a bar tool in an embed): draws one frame and downloads the canvas at its device resolution as `turbofan-<open point or view>.png`, on the studio gradient (transparent in a `bg=transparent` embed), with the model's CC BY credit line (title, author, licence, "modified") drawn into the bottom-left corner. `src/app/snapshot.ts`.

Product data: `product.json` schema v1 adds optional `story`, `regimes`, `specs`, `cta`, `environments`, `dimensions` and `camera.phoneYaw`; `npm run build` validates it (`scripts/validate-product.mjs`).

Numbers and units are data, formatted per language (`src/format.ts`, `Intl.NumberFormat`): a spec or dimension `value` is a number, a text, a `{ en, tr }` text or a quantity, `{ "n": 374.5, "dp": 1, "unit": "kN", "alt": { "n": 84200, "unit": "lbf" } }` (ratio: `{ "ratio": [9.6, 1], "dp": 1 }`), which reads "374.5 kN (84,200 lbf)" in English and "374,5 kN (84.200 lbf)" in Turkish. A spec may carry a `note` (short line under it, used for the IP / HP / LP expansions). A part may list `hideWhenExploded` mesh names: the model's ring of balls at the fan hub has nothing to hold it once the hub opens, so that mesh fades out as soon as the engine is exploded.
About figures cannot drift: the JavaScript, model and first-visit sizes are written at every build to `dist/build-stats.json` (`scripts/build-stats.mjs`, a Vite plugin, so the publish script gets it too) and read by the About dialog when it opens (`about.performance[].stat`); the model geometry is counted from the loaded model (`live: "geometry"`); the per-frame triangle count is live and explained under the table. Only the load times are typed in (measured on a date, in `about.performanceNote`). The story invitation takes its length from the sum of the step durations. The request-info button (a `#` link in the sample) opens a short customer-facing note; point `cta.href` at a real contact URL or `mailto:` and it opens that instead.

## AR ("see it in your space")

On a phone or tablet that can do it, an AR button (header, icon only; in an embed it is in the bar and off by default, `tools=ar`) opens a small choice, **Real scale · 8.3 m** or **Tabletop · 50 cm** (`src/app/ar.ts`). iOS hands the chosen USDZ to AR Quick Look; Android runs an in-page WebXR session (below). Quick Look lets the visitor pinch-scale on top of the preset (no `allowsContentScaling=0`); the WebXR session keeps the true scale and a tap moves the model. Nothing AR-related is fetched on a visit: the iOS links are only built, the WebXR chunk loads when the visitor touches the button, the GLB after the tap. No button on desktop, in Android WebViews or in Firefox. Cost to the first visit: about 1 kB gzip of JavaScript (the WebXR module is a separate lazy chunk).

- **iOS** (Safari, `relList.supports('ar')`): AR Quick Look. Each option is its own `<a rel="ar" href="engine.usdz"><img></a>` (the documented pattern: Apple, "Previewing a Model with AR Quick Look").
- **Android** (Chrome, not a WebView): in-page WebXR, `src/app/xr.ts`, a lazy chunk with the bundled three (the site's CSP blocks CDN imports). The button is created hidden and shown only after `navigator.xr.isSessionSupported('immersive-ar')` resolves true; on false or an exception it is removed, so there is no half-working button. A tap on a size calls `requestSession('immersive-ar', { requiredFeatures: ['hit-test'], optionalFeatures: ['dom-overlay', 'light-estimation'], domOverlay })` first (inside the tap's user activation), then loads that size's GLB. A reticle follows the hit test; the model is placed on the first floor hit that holds for 3 frames (a few misses are forgiven, because hits are sparse in a dim room; planes whose normal does not point up are ignored), stands with the bottom of its box on the floor, at 1 unit = 1 m, with its long axis turned toward the camera; a tap (XR `select`) moves it to the reticle. Lighting: a small studio environment, a hemisphere and a sun, replaced by the device's light estimate when it gives one; a soft blob shadow sits under the model. The DOM overlay has a 44 px close button (placed 72 px from the top, or the safe-area top plus 60 px if that is more, so Chrome's toolbar does not cover it) and a one-line hint ("Point at the floor and move slowly", after placement "Tap to move"). The main viewer's renderer is borrowed for the session and its loop is paused (`src/app/arState.ts`); on `end` the pixel ratio, clear colour and canvas size are restored (the XR scene has its own camera, so the viewer's camera and focus are never touched). The reference space is `local` (`renderer.xr.setReferenceSpaceType('local')`): three asks for `local-floor` by default, and phones such as the Samsung A32 refuse it with NotSupportedError. A denied permission or a failed start shows a short TR/EN message in the toast and leaves the page as it was. The Scene Viewer intent was removed: on the test phone Scene Viewer closes about 100 ms after it opens, even for Google's sample model (Google app 17.68+ regression, arcore-android-sdk issues 1795, 1797, 1752). In a cross-origin iframe the embedding page needs `allow="xr-spatial-tracking"`. The AR GLBs stay plain glTF 2.0 (no extension), which is what the WebXR path loads too.
- **Files** (`public/products/turbofan/ar/`, listed in the `ar` block of `product.json`: `sizes[]` with `usdz`, `glb`, `lengthM`, `label`, optional `triangles`, and a `note` shown in About): `engine.usdz` + `engine-ar.glb` (8.28 m, the scale at which the fan is 3.00 m) and `engine-50cm.usdz` + `engine-ar-50cm.glb` (0.5 m). +Y up, 1 unit = 1 m, centred, on a two-cradle transport stand whose underside is y = 0 (on the floor, or on the table). The CC BY credit is in the GLB `asset.copyright` and in the USDZ as user properties on the root prim.
- **Build** (offline; the output is committed): `node scripts/build-ar.mjs [product]` takes the plain version of a generated model (`scripts/model/ar-<id>.mjs`, for the turbofan `ar-turbofan.mjs`: plain materials, because shader surfaces do not reach AR viewers) or else `model.glb`, merges the meshes per material, simplifies to the budget, scales to each `lengthM`, adds the stand and writes the GLBs; the USDZ step runs `scripts/model/ar-usdz.py` in headless Blender (`$BLENDER`, else `blender` on the PATH; `--no-usdz` skips it). The build (`prebuild`, `scripts/validate-product.mjs`) accepts an optional `ar` block and checks its paths exist; a product without `ar` shows no button.
- **Checks**: `blender -b --factory-startup --python scripts/model/ar-check.py -- <file.glb|file.usdz> <out.png> [cube edge m]` opens an asset again, prints its size, floor and materials (Y up and 1 m units survive the USDZ round trip) and renders it next to a reference cube (1.8 m, or 0.18 m for the tabletop one). `npx gltf-validator <glb>` reports 0 errors, warnings, infos and hints. `SMOKE_ONLY=ar node scripts/smoke.mjs`: the files, emulated iPhone, iPad, Pixel, WebView and Firefox user agents, the iOS links, Android with a stubbed `navigator.xr` (supported / not supported / throws: the button appears only on yes, the options have no intent links, a refused session shows the toast), no AR request before a tap, embed and configurator.
- **Only a real phone can confirm**: that Quick Look opens the files at the stated size, and on Android the whole WebXR session (the camera permission prompt, placement on a real floor, the look of the metals under the estimated light, the close button and the return to the viewer), and AR inside a cross-origin iframe (embed). On a Samsung A32 the session starts, the camera works, the hint shows and closing returns to the page, and the moved close button was tapped in a real AR session (builds and dates: [EVIDENCE.md 3.6](EVIDENCE.md#36-real-devices-build-86864ec-2026-12-21)); screenshots are kept with the research files, not in this repo. Not confirmed: placing the model on a real floor.
## Lite model (first open)

Every visit starts on a small proxy model, also a warm visit and a fast link; the full model is swapped in later without a visible step. `scripts/make-lite.mjs` (runs in `prebuild` and `predev`) writes `public/products/<id>/model-lite.glb`: the same node names, hierarchy and transforms (explode groups, variant nodes, animation nodes, part nodes). For the pump it is the full model simplified to about a tenth of the triangles (textures cut to 384 px WebP); for the generated turbofan it is built from the same definition with fewer steps. A hook per product (`scripts/model/lite-<id>.mjs`) sets paint colours, baked shade and the light tier's middle model. The source hash is stored in the file, so it is rebuilt only when the model or the script's settings change (`--force` rebuilds). The build puts file and hash into the speed manifest, and the page starts both downloads at the first parse.

- **Runtime** (`src/loader.ts`, `src/app/lod.ts`): the viewer (rig, hotspots, parts, cards, dock, Inspect) is built on the proxy; only a proxy still missing 400 ms after the full model has arrived is given up. When the full model is decoded, its surfaces are applied (`src/look/`), its materials are prepared over a few frames, compiled with `renderer.compileAsync` and the parts are swapped in three groups over three frames: explode amount, view mode, selection, highlight and spin carry over and the camera is not touched. Where the browser has no `KHR_parallel_shader_compile` (Firefox), one shader is compiled per frame first.
- **What waits for the full model:** Save PNG (`app.lod.whenFull`). The soft-switch peer reports ready only after its own swap.
- **Data Saver / 2g:** the proxy is fetched first and the full model starts only after it. **Embeds** use the same path.
- **Adding a product:** `npm run build` makes its lite file; check the sizes it prints and that the silhouette holds (`node scripts/smoke-lite.mjs` also runs the swap).

## Light tier (weak phone GPUs)

`index.html` picks the tier before it asks for model bytes: `?gpu=light|full`, else the choice remembered from an earlier visit (`localStorage` `sc-gpu`, 14 days), else mice and Apple devices get the full tier, and a list of older or small mobile GPUs, or little memory, gets the light tier. The light tier draws with cheaper lighting and vertex colours (`src/look/light.ts`) and never downloads the full model: the pump uses `model-mid.glb` (swapped in like the full one), the turbofan stays on its light model. A touch device on the full tier that stays slow lowers its resolution first and, if that is not enough, changes to the light tier (`src/app/loop.ts`). `scripts/smoke-light.mjs` checks the tier.

## Water flow in the Factory, soft switch, lazy rooms

- **Water flow in the Factory.** In Studio the pump's water runs through the faint ghost stubs (`flow.stubs`). In the Factory the ghost stubs go (`layer.setStubs({ ghost: false, suction, discharge })`, applied by `src/app/environment.ts` whenever the factory becomes the target, restored with `setStubs(null)` when it is left) and the streamlines run along the real pipes: `buildPipework` (`factory-parts/pipework.ts`) returns the centre lines of the suction line (floor collar, long bend, flange face) and the discharge line (flange face, riser through the valve, bend, run to the wall); `Factory.flowPaths` adds the plinth height to put them in model space. The suction list ends at the flange face, the discharge list starts there (`waterFlow.ts` reverses the suction one and uses the points as authored, dense in the bends). While the water shows, the pipes turn see-through (Normal ~0.38, no depth write, so the lines are not hidden by them), stay as faint ghosts in X-ray and casing off (>= 0.2) and go with the rest of the pipework when the pump is exploded; the room and the worker stay. Switching Studio / Factory re-routes the lines live.
- **Soft switch with environments.** The peer state carries the environment. The product that is shown keeps it only when it lists it (hangar to hangar); otherwise it opens in its own default, the Studio (turbofan in the Hangar to the pump: Studio; pump in the Factory to the turbofan: Studio, the turbofan leaves the Hangar). `enter()` sets it instantly before the copy is shown, so the first visible frame is the right room; a copy whose wanted room is not built yet is not shown (the switch falls back to the reload, which carries `env=` in the hash and ignores a room the product lacks). A paused copy never writes the address; the environment's `env=` is mirrored to the top page like the rest of the hash.
- **Lite proxy and the lazy room.** The factory, the worker and the pipework are built only after the lite to full swap (`environment.preload()` waits for `lod.whenFull`), so their compile never shares frames with the swap. A room asked for earlier is built at once on the proxy's bounds (the proxy keeps the silhouette within 3 mm on the pump), so nothing sits mis-scaled on the model.

## Performance notes

- Renderer pixel ratio is capped at 2 (1.25 on touch devices and weak machines: 4 cores or fewer, 4 GB or less).
- The page paints at once with a real progress bar. `index.html` starts `index.json`, `product.json` and the model downloads before the scripts have arrived; the loader closes on the first rendered frame, all shaders are compiled during load, and the casing keeps one material variant so x-ray and casing off never recompile.
- One timing token (`--dur`, 0.3 s) and one easing (in-out cubic) drive all UI motion; `prefers-reduced-motion` turns camera flights, explode and reveals into cuts and short fades and stops the intro rotation.
- GLTFLoader and Meshopt are dynamic imports. Draco and KTX2 are imported (decoders copied to `public/vendor/` at build) only when the GLB's extension list asks for them, so the Meshopt-only sample never downloads them.
- Phone first load: the product name is painted by the inline script in `index.html` as soon as `product.json` arrives. `node scripts/load-profile.mjs` replays a phone on Slow 4G with a 4x slower CPU and prints FCP and the time until the model is drawn; `node scripts/load-shots.mjs <dir> <tag>` saves settled-view screenshots for before/after checks.
- On touch devices with a dense screen the resolution drops to 1 when frames stay slow (`src/app/loop.ts`).
- Intro turn on time (`src/stage.ts`, `turnDt`): the slow turn of the intro runs on time, not on frames, with the frame time smoothed, so a 120 Hz screen turns at the same speed as a 60 Hz one and a late frame is made up over the next ones instead of in a leap.
- Rooms are built in steps: the Hangar and the Factory (and the dressing of both) are built one merged group at a time, each in its own idle slot, so no single frame is held for long while the intro's model turns.
- `npm run build` lists the initial-load and lazy files with raw and gzip sizes.

## Deployment

Serve the model compressed. In the current build the turbofan's `model.glb` is 1.34 MB raw and about 0.40 MB with brotli (`dist/build-stats.json`). Many hosts compress text types automatically but not `model/gltf-binary`, so check it on the real host and, if needed, add `.glb` to the compressed types or ship pre-compressed `.glb.br` files with `Content-Encoding: br` (and `Content-Type: model/gltf-binary`). Verify:

```
curl -sI -H 'Accept-Encoding: br, gzip' https://YOUR-HOST/products/turbofan/model.glb | grep -i -E 'content-encoding|content-length|content-type'
```

`content-encoding: br` (or `gzip`) must appear, and `content-length` should be well below the raw 1.34 MB. Give the hashed `/assets/*` files a long cache lifetime (`Cache-Control: public, max-age=31536000, immutable`). `scripts/publish-site.sh` is the owner's own publishing script (it builds with `BASE_PATH=/<TARGET>/` and copies the result into a separate site repository, which must exist on that machine); any static host works the same way with `BASE_PATH` set to the sub-path.

## Sales page (`overview/`)

A short bilingual (TR/EN) product page for machine manufacturers, served at `<base>overview/` (published by the owner at https://bilaxten.art/showroomv2/overview/). It is a second Vite page (`overview/index.html`, `overview/landing.css`, `overview/landing.ts`, see `build.rollupOptions.input` in `vite.config.ts`) and imports no three.js: the hero shows a poster and starts the real viewer (`?embed=1` in an iframe) only when the visitor presses **Launch live demo**. The URL is `overview/` and not `product/` because the data folder is already `products/`. The viewer's About panel links to it ("About this product").

- Screenshots in `public/overview/img/` come from the real build: `npm run build && node scripts/landing-shots.mjs` (the AR shot fakes only the WebXR capability check, so the real AR chooser shows).
- The contact in the **Request a demo** mailto and the address line come from the build-time variable `VITE_CONTACT_EMAIL` (`MAIL` in `overview/landing.ts`, set in `.env.local` or in the shell, template in `.env.example`). Without it the page shows the placeholder `demo@example.com`, which is not a real mailbox. The subject is pre-filled per language.
- The times on the page were measured on the live site on 22 December 2026 (build `d3a3766`), with the conditions in the small print; the table is in [EVIDENCE.md 3.9](EVIDENCE.md#39-load-order-360bb47-against-d3a3766-2026-12-22). Change them only after measuring again.
- `scripts/landing-review.mjs <dir>` writes full-page shots at 1440, 820 and 390 plus a sheet; `scripts/smoke-landing.mjs` (part of `./t fast`) checks no console errors, no viewer/three.js request before the click, the mailto subject and the language toggle.
- `scripts/publish-site.sh` sets the absolute og:url, og:image and canonical for both pages.

## Scroll story (`story/`)

A page that tells the product as you scroll: whole, then taken apart, then the air (turbofan) or the water (pump set). Served at `<base>story/` (`?product=turbofan|pump-set`, `?lang=tr`). The entry is `story/index.html` -> `src/story/main.ts`; the scene (`src/story/scene.ts`) reuses the app's Stage, loader, lite proxy, Rig and flow layers. The arc of each product is data in `src/story/arc.ts`; the panel text is read from `product.json` and the i18n tables, with a few short connecting lines in `src/story/text.ts` (EN and TR).

- Native scrolling only: the scene reads the scroll progress and eases toward it (frame-rate independent damping). Nothing calls `preventDefault` on wheel or touch, the viewer's orbit controls are disposed, the canvas is `touch-action: pan-y`; a horizontal drag turns the machine up to 26 degrees and it springs back.
- The scene renders only while something changes (easing, flow, drag) and not while the canvas is off screen or the tab is hidden.
- `prefers-reduced-motion`: each panel is a still state (no easing, no flow animation). Without WebGL the poster and the text panels remain.
- The story page has its own entry, so its code is not part of the main app's first load.

**Embedding.** An iframe with `?embed=1&mode=scroll` inside a tall section, plus a ~0.9 kB host script that posts the scroll progress. `storyEmbedSnippet({ url, product, lang, heightVh })` in `src/story/embedSnippet.ts` returns the HTML string (for the embed configurator to offer); `story/embed-demo.html` shows it working. The iframe accepts only `{ type: 'showroom-scroll', progress }` from its parent window with a finite number in [0, 1] and drops everything else (`src/story/messages.ts`).

- `scripts/smoke-scroll.mjs` (in `./t fast`; `SMOKE_BROWSER=firefox|webkit` for the other engines) checks the above. `scripts/story-sheet.mjs <dir>` writes the contact sheet and `scripts/story-clip.mjs <dir>` records the scroll clips.
