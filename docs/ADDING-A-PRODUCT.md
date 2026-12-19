# Adding a product

A product is a folder: `public/products/<id>/model.glb` plus `public/products/<id>/product.json`, listed in `public/products/index.json`. No code change is needed to load it, switch to it, tour it or explode it. The second product, the pump set, was added this way (commit `54afdf9`), and its configurator, environments and flow layer were later added as data too. The scroll story page (`story/?product=<id>`) works for any product without changes.

What the build does for you: `npm run build` runs `scripts/validate-product.mjs` first and stops on any error, so a broken product file fails the build instead of showing up in the browser. It checks, against the product's own GLB, that every node, material and variant name you refer to exists. The same `prebuild` step runs `scripts/make-lite.mjs`, which writes the product's light first-open model (`model-lite.glb`) next to `model.glb`.

## The seven steps

1. **Prepare the model.** One glTF node per explodable part, node origin on the explode or rotation axis (the origin is the pivot), housing parts as separate nodes so they can be ghosted. Units: any consistent unit; the turbofan uses metres with the axis along +X, the pump metres with +Y up.
2. **Optimise it.**
   ```sh
   node scripts/optimize-model.mjs raw.glb my-product            # writes public/products/my-product/model.glb, prints sizes and node names
   node scripts/optimize-model.mjs raw.glb my-product --simplify 0.5 --texture-format webp
   node scripts/optimize-model.mjs raw.glb my-product --simplify-map rules.json   # per-mesh ratio by name regex; unmatched meshes stay untouched
   ```
   Meshopt is the default compression; Draco and KTX2 are available (`--compress`, `--texture-format ktx2` needs `toktx` on the path). The node hierarchy is kept. If there is no usable source model, a model can be generated in code instead: `scripts/model/build-pump-set.mjs` is the worked example (690 lines, no image files stored).
3. **Write `product.json`.** Copy the closest existing one (`public/products/placeholder/product.json` is the smallest, 6 parts; `pump-set` shows configurator, environments, story and dimensions). Set `schemaVersion: 1`, `model.src: "model.glb"`, and fill in `parts[]` (node names from step 2), `hotspots[]`, `animations[]`, `tour[]`. Every text is `{ "en": "...", "tr": "..." }`; a plain string is rejected. Field reference: the `product.json` table in the README sections kept in [ENGINEERING.md](ENGINEERING.md#appendix-reference). Optional: `model.round` lists the node names of smooth outer shells to subdivide at load time (full model only, no download; see [REFERENCE.md](REFERENCE.md)).
4. **List it** in `public/products/index.json`: `{ "id": "my-product", "title": {...}, "short": {...} }`. With two or more entries the product switcher appears by itself. Set `default` to make it the landing product.
5. **Validate.**
   ```sh
   node scripts/validate-product.mjs my-product
   ```
   Typical findings it catches: a hotspot pointing at a part that does not exist, a tour step with an unknown hotspot, a part whose `node` is not in the GLB, a text without a Turkish version, a spec with no source URL, a story step with no camera pose.
6. **Look at it.** `npm run dev`, open `?product=my-product`. Then render posters for the fast first paint: `npm run build && node scripts/make-posters.mjs my-product` (writes `public/poster/my-product-*.webp`; the build's speed manifest picks them up). Optional: `node scripts/model/inspect-glb.mjs public/products/my-product/model.glb`. The scroll story's own opening posters come from `node scripts/story-posters.mjs` (needs a build; the products it renders are listed in the `PRODUCTS` array at the top of the script, so a new product needs an entry there).
7. **Check and build.** `./t fast`. Copy the pattern of `scripts/smoke-product2.mjs` into a smoke file for the new product (loads without console errors, explode, a card, the configuration code if any). `npm run build` enforces the 250 kB initial-JavaScript budget; a product adds no JavaScript to the first visit. The build also writes `public/products/my-product/model-lite.glb`; check the size it prints (the two shipped light models are 215.8 kB and 232.4 kB) and keep the file with the model: the viewer shows it first on a cold open (`node scripts/smoke-lite.mjs` runs the swap).

## Optional blocks, each validated

| Block | What it gives | Rule enforced by the validator |
|---|---|---|
| `specs[]`, `dimensions.items[]` | counted model facts, real-machine figures, dimension lines | every spec needs a source URL; a dimension with `basis: "real"` needs an official source and the quoted passage, and the domain must be on the validator's allow-list (`OFFICIAL` in `scripts/validate-product.mjs:170`, currently the turbofan's two sources: extend it for your own, or use `basis: "model"`) |
| `configurator` | picker panel, live node swap, `#cfg=` code, quote with configuration | variant nodes `<part>__<choice>` must exist in the GLB; paint finishes can ship as `KHR_materials_variants` |
| `environments` | Studio plus a second scene (hangar, factory) | a product without it shows no environment control |
| `story`, `regimes` | the story chapter, operating regimes | each step needs a caption, a duration and a hotspot or its own camera view |
| `airflow` or `flow` | flow layer (air along computed paths; water through a pump, `flow.kind: "water"`) | colours, parts and hotspots it names must exist |
| `ar` | AR button, two sizes | the listed files must exist; build them with `node scripts/build-ar.mjs my-product` (needs Blender for USDZ) |
| `cta` | quote button target (`mailto:` or a form URL; a value starting with `#` opens an inline demo note) | |
| `ui` | per-product wording for buttons and invites | both languages |

## What a new product does not need

No new route, no new component, no rebuild of the engine: loading, hotspots, parts list, cards, tour, share codes, embed mode and the language switch are all driven by the same file. Two things are not data today. A product's own environment scene (a hangar or a factory) is a lazy code chunk; a product without one just has the studio. The beats of the scroll story are authored per product kind in `src/story/arc.ts` (turbofan, pump, or a generic three-beat arc), with connecting lines in `src/story/text.ts`; a new product gets the generic arc.

## What was and was not verified

The steps above are assembled from the scripts' own usage notes and the repository. The pump set is the working proof for steps 2 to 5 and 7. The full procedure was not run on a fresh third product for this page. The `placeholder` product (6 parts, generated in code) is the smallest example that passes the validator.
