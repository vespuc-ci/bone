# Modeling with Bone

Run `./out/csbone rules` to list topics by group. Ask for just the operations you need: `./out/csbone rules on` also explains `machine` and `face`. Shared prerequisites appear once.

## Choose a technique

Start with `./out/csbone rules techniques`, then `./out/csbone rules profile-join` for a small, measurable section extrusion and attached cap. Use `rules section extrude follow control range feature evidence` for the relevant syntax. The workflow compares a fixed base, a growing post and its following cap before and after a narrow edit; it also demonstrates recovery from an out-of-range value. Reopen the GLBs to verify the geometry, not just the reported frames. Contact evidence does not establish visual quality.

## Start without an existing model

The starter returns one complete recipe in `example`. Save it to a fresh path with `jq`. The cap follows the stem's end, so changing the height moves the cap without changing its thickness.

```sh
b=./out/csbone
"$b" rules starter | jq -erj .example > out/peg.bone
"$b" check out/peg.bone A
"$b" inspect out/peg.bone A
"$b" context out/peg.bone A control:height
rev=$("$b" inspect out/peg.bone A | jq -er .revision)
"$b" edit out/peg.bone A "$rev" control:height 60mm out/taller.bone
"$b" select out/taller.bone A
"$b" export out/taller.bone A out/taller.glb
```

`context` includes the active expression and its source (one-based line, zero-based half-open byte span). It follows field expressions, not mesh placement. The starter has no downstream fields, yet `select` shows the cap's frame at Y = 60 mm. Ask for up to 16 IDs; narrow the request if the report exceeds 16,384 bytes.

Try `follow stem.edn` instead of `follow stem.end`. `check` returns `E_DOCUMENT` on stderr. Find `detail.input` on `detail.line` (5), choose `stem.end` from the message and check again. Suggestions name earlier references, not verified edits. `at` takes a position; `follow` also needs axes. A successful check doesn't judge appearance or guarantee that parts fit. Reopen the export and compare both the moving and fixed parts.

## Pick an example by what should change

| Goal | Example | Topics for `rules` |
| --- | --- | --- |
| Raise a hinge and carry the shade with it | [Lamp](examples/lamp.bone) | `anchor at rotate` |
| Raise the top flange and adjust thread pitch | [Sewing spool](examples/spool.bone) | `revolve sweep repeat follow` |
| Fit a taller roll without moving the base | [Towel holder](examples/towel_holder.bone) | `revolve extrude socket follow` |
| Resize a cabinet and add shelves together | [Cabinet](examples/cabinet.bone) | `control derive range linear` |
| Change a shade without moving its mount | [Pendant](examples/pendant.bone) | `preset when seeded` |
| Widen a grille without widening its slots | [Radio](examples/radio.bone) | `machine cut linear` |
| Space rounded vents across a wider lid | [Receiver](examples/receiver.bone) | `panel through join edge` |
| Seat a round indicator in a side panel | [Espresso](examples/espresso.bone) | `section pocket fillet` |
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

## Expose a small set of controls

Declare `control width = 60cm` for a public input and `derive stock = 18mm` for a fixed dimension. A derived value can also use earlier names, as in `derive opening = width - 2*stock`. Unlike a literal `param`, even a literal `derive` is read-only. Filter `inspect` fields by `control: true` for the public inputs. A style override on a control must be a literal of the same kind.

`preset wide = width:90cm, shelves:4` sets defaults for previously declared controls. `inspect` lists presets with their active IDs. Applying one writes ordinary literals into a new source, not a persistent link to the preset. Explicit ID/value pairs override its defaults. The combined limit is 16 distinct fields. If a control violates a range, `detail.correction` is present only when retrying that value with the other edits passes model validation. Nothing is applied automatically.

Use `| when enabled` on a part with a scalar switch (0 or 1). The switch acts before repetition, so it cannot use `i`. A disabled part has no endpoints; guard dependent parts too. For repeatable variation, `seeded(seed)` maps a unitless integer from 0 through 1000000 to a scalar in [0, 1). Multiply by a dimension to set the size of the variation.

The cabinet cannot fit six shelves at its original width. Change both controls in one edit. For the pendant, keep the table preset's depth and studs but override its diameter:

```sh
b=./out/csbone
src=examples/cabinet.bone
rev=$($b inspect "$src" C | jq -er .revision)
$b edit "$src" C "$rev" control:shelves 6 control:width 1000mm out/wide.bone
src=examples/pendant.bone
rev=$($b inspect "$src" C | jq -er .revision)
$b preset "$src" C "$rev" table control:diameter 380mm out/table.bone
```

## Attach parts

- `at` follows position only. `start` and `end` are section centers, not bounding-box corners. Without placement, a sweep keeps its path coordinates.
- `follow` inherits the parent's axes, including reflections. Rotation is local; `offset` stays in world axes.
- `on` aligns local +Y with a named machine face. A cut that splits or removes the face breaks the attachment. Fix the named region rather than guessing a face by index.

For a closed `skin`, keep end sections visible from their centers so the cap triangles stay inside. Inspect the result after strong deformations: `check` cannot rule out every self-intersection.

## Reuse an assembly

Run `./out/csbone rules import override follow frame` for the related syntax. Save this fragment as `supports.bone`:

```text
component post height radius = cylinder radius,height
component leg height radius = frame
socket top = 0mm,height,0mm | rotate 0deg,0deg,15deg
member stem steel = post height,radius
```

Next to it, save `stand.bone`:

```text
model Stand
paint steel = 0.3,0.3,0.3
import = supports.bone
control rise = 40cm
control wider = 24mm
part legs steel = leg rise,18mm | linear 2,30cm,0mm,0mm | override legs_1 radius wider
part pivot steel = frame | follow legs_1.top
part head steel = box 80mm,20mm,40mm | follow pivot.start
```

Change `rise` to move both tops and the head. Change `wider` to resize only `legs_1.stem`. An `override` names a root from this call, not a member or socket. Set each argument once per root, with the original unit kind. Patterns, `mirror` and `when` belong on the `part` call. Arguments evaluate in the caller; the component sees its arguments and values in scope at declaration.

A component starts with a built-in shape or a meshless `frame`. Put its members and sockets immediately below it. Their coordinates are lengths from the placed start in its local axes; optional `rotate` takes three angles. A member can call another component, with one local `at` and one `rotate` at most. A socket names an attachment, not a part. Here `follow` carries the socket tilt through the pivot to the head; `at legs_1.top` instead would place the pivot upright at the same point.

Declare member paints before importing. Libraries share the model's namespace and contain only `#` comments, `import`, `component`, `member` and `socket`. Each `.bone` path is relative to the including file, without `..`. Bone loads paths once, depth first, at the import site. Imported paths and contents affect the revision and geometry cache. Edits write only the root file; keep identical libraries at the same relative paths beside the output.

Limits: 32 imported files totaling 65536 bytes, separate from the 65536-byte root. No import cycles or recursive components. At most 16 component levels, 1–512 meshes and 2048 frames total, counting meshes, virtual frames and sockets.

### Read assembly transforms (`select.frames`)

`./out/csbone select stand.bone C` returns mesh picks in `parts` and the complete ordered `frames` array, even when a selection filters the picks. Virtual frames have coincident start and end. Neither virtual frames nor sockets consume a mesh index or pick.

Use each frame's `key` and explicit `parent` (empty for world), not dots in a name or the pick's `one:` prefix. A `part`, `frame` or `socket` follows its parent in the array. Members and sockets belong to their immediate root. `follow` names the socket itself or the owner of the endpoint as parent; `on` uses the face's owning part. A top-level `at` supplies position only, never a parent.

`origin_mm` is the world start or socket position in Y-up millimetres. The world basis `B` has columns `x`, `y`, `z`; preserve reflections. For parent `(p, P)` and child `(c, C)`, the parent-local translation is `transpose(P) * (c - p)` and the local basis is `transpose(P) * C`. The GLB stores these transforms as column-major node matrices with translations in metres. Mesh positions are local to the node. To recover world positions, compose the matrices from the scene root down to the mesh, including any meshless ancestors.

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

For `fiber/1` cloth use Standard, not Layered. The GLB embeds sRGB base color, +Y tangent normals and linear occlusion, roughness and metallic (R/G/B), without the old paint factors. Height is an alternative to the normal map; sheen and anisotropy are not exported.

## Change only the tabletop

The console uses `tabletop` for the slab and `timber` for the case. A binding follows a paint, not a triangle selection. Use distinct paint names for regions you want to edit independently. Leave them unbound for ordinary paint or built-in textures.

Copy `examples/console_table.bone` and `examples/supports.bone` together into `out/`. Add `material tabletop = walnut/manifest.json` to the model for a finished native `fiber/surface/1` package. Keep the maps beside the manifest. No generator is needed. Use a full square native bake, not a channel subset or a renderer-specific packing. For editable wood, replace the path with `walnut.fiber` containing `family = walnut` and export with the same cache and generator flags as above. Surface recipes use `surface bake`, not a cloth profile. For recipes with external image inputs, bind a finished package instead.

Run `csbone bindings out/console_table.bone C paint:tabletop` and compare the indexed charts after editing `control:width`. Chart lengths describe the source UVs. Export converts each axis to the bound tile repeat in mm. Rounded box caps run source U along local X. Fiber walnut, oak and pine have grain along V, so Bone rotates metric charts and their tangent frames a quarter turn: exported V follows source U. In mesh-local space, `TANGENT.xyz` points along increasing U, and `-TANGENT.w * cross(NORMAL, TANGENT.xyz)` points along increasing V. The glTF normal map's +Y (green) axis is the opposite: `TANGENT.w * cross(NORMAL, TANGENT.xyz)` points toward decreasing V, up the image from its top-left UV convention. If rebuilding that cross product in world space, account for the determinant sign of the instance transform, including reflections.

The middle band follows the rim and is approximate. The rolled transitions contract near the corners and have unknown scale. Pleats measure across a sampled middle row and along one side, not across the projected span. Folds and hems can stretch locally. Cushion crowns are approximate; rolled cushion edges and unsupported charts have unknown scale. A part can appear in both warning lists.

## Use maps without Fiber

Point `material tabletop` at a local JSON file like this. Paths start at the JSON file and must stay inside the project.

Use non-interlaced PNGs with only IHDR, IDAT and IEND chunks. Strip extra metadata before binding.

```json
{"schema":"bone/maps/1","pixels":512,"tile_mm":100,"base_color":"color.png","normal":"normal.png","orm":"orm.png"}
```

Supply three distinct square RGB8 PNGs of the stated size (256–2048 pixels, 1–2000 mm repeat). Use sRGB color, linear tangent-space +Y normals and linear occlusion/roughness/metallic in RGB order. For glass, add both `"transmission":0.9` and `"ior":1.52` (ranges 0–1 and 1–2.5). Bone also reads these constants from native Fiber fields. Viewers need `KHR_materials_transmission` and `KHR_materials_ior` for that appearance. This is a thin surface, not volumetric absorption or a thickness simulation.
