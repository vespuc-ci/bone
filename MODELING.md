# Modeling with Bone

Pick an example by what should happen after an edit. Pass the topics to `./out/csbone rules` for syntax and prerequisites. For instance, `./out/csbone rules on` also explains `machine` and `face`. For other topics, see the [accepted names](src/rules.blood).

| Goal | Example | Topics for `rules` |
| --- | --- | --- |
| Raise a hinge and carry the shade with it | [Lamp](examples/lamp.bone) | `anchor at rotate` |
| Widen a grille without widening its slots | [Radio](examples/radio.bone) | `machine cut linear` |
| Keep a part seated when the bracket rotates | [Bracket](examples/bracket.bone) | `face on` |
| Move a wheel and fender as a unit | [Scooter](examples/scooter.bone) | `component member` |
| Widen a vessel without changing its mouth | [Vase](examples/vase.bone) | `revolve` |
| Reshape a bag without lifting its base | [Weekender](examples/weekender.bone) | `row skin` |
| Draw a curtain without stretching the fabric | [Curtain](examples/curtain.bone) | `pleat` |
| Keep piping on a cushion as its width changes | [Armchair](examples/armchair.bone) | `contour meridian radial loop` |

## Choose the edit target

Use `inspect` to find an editable `definition_id`. The lamp's rod is `style:A:rod` in A but `param:rod` in C. Editing a base parameter can affect both styles. Use the same source revision and style for discovery and editing. On `E_REVISION`, inspect again.

`context` reports dependencies, not additional edit targets. In the armchair, the usable seat width depends on both arms and the allowance. A bound can change without the current value changing.

For a component, use `select` to distinguish a group from one member. Moving the root moves its members too. Locking a member also blocks indirect moves.

## Attach parts

- `at` follows position only. `start` and `end` are section centers, not bounding-box corners. Without placement, a sweep keeps its path coordinates.
- `follow` inherits the parent's axes, including reflections. Rotation is local; `offset` stays in world axes.
- `on` aligns local +Y with a named machine face. A cut that splits or removes the face breaks the attachment. Fix the named region rather than guessing a face by index.

For a closed `skin`, keep end sections visible from their centers so the cap triangles stay inside. Inspect the result after strong deformations: `check` cannot rule out every self-intersection.

## Match materials to a GLB

```sh
./out/csbone bindings examples/armchair.bone C paint:upholstery
```

This selects the seat and back cushions, not the piping or wood. Keep the slot ID, revision and style alongside the export. Rediscover after edits: material indices can change and two paints can share the same image.

`uses[].charts` partitions a primitive by index elements, not bytes or triangles. A chart describes scale, not a new paint. These are the original coordinates and metrics. For a bound material Bone already multiplies each known axis by `mm_per_uv / repeat_mm` in the GLB; do not scale it twice. `exact` describes planar scale; `approximate` uses projection, so a curved path can be longer. Never assume a physical repeat for `unknown`. Rolled edges continue the crown coordinates to avoid a seam, but folds can stretch the pattern. A primitive with no metric keeps its original UVs.

## Replace the upholstery

Put a finished Fiber Standard `manifest.json` and its eight PNGs under `out/linen/`. No recipe or Fiber installation is required. Add `material upholstery = linen/manifest.json` to a copy of the chair in `out/`, or let `bind` do it:

```sh
b=./out/csbone
src=examples/armchair.bone
rev=$("$b" bindings "$src" C paint:upholstery | jq -er .revision)
"$b" bind "$src" C "$rev" paint:upholstery linen/manifest.json out/chair.bone
"$b" check out/chair.bone C
"$b" export out/chair.bone C out/chair.glb
```

`bind` writes a new document and changes only the reference if it exists. Paths are relative to the **new** document. `bindings` shows the reference and affected parts even before the maps exist. `check` validates the files without generating any. On a material error, read `detail.definition_id`, `channel` and `source` (line and half-open byte range in the model).

For an editable version put `preset = linen` and `color = 497C83` on separate lines in `out/linen.fiber`. Set `CSFIBER` to the absolute path of a local `csfiber` you trust:

```sh
cache=$(mktemp -d)
rev=$("$b" bindings out/chair.bone C paint:upholstery | jq -er .revision)
"$b" bind out/chair.bone C "$rev" paint:upholstery linen.fiber out/editable.bone
"$b" export out/editable.bone C out/blue.glb --cache "$cache" --csfiber "$CSFIBER"
```

Change `color` to `B54732` and export to a fresh name with the same options. `geometry_builds` stays at zero on the second export; `material_bakes` counts new bakes, not cushions. A width edit rebuilds geometry, not the weave. Move the model and its relative files together. Keep the private, disposable cache separate. Use `--size` for recipe resolution (256–2048, default 512), not for physical scale.

Only `fiber/1` Standard cloth is supported. The GLB embeds sRGB base color, +Y tangent normals and linear occlusion, roughness and metallic (R/G/B), without the old paint factors. Height is an alternative to the normal map; sheen and anisotropy are not exported. The report lists omitted channels and any parts with approximate or unknown regions. See `csbone rules material` for the short form.
