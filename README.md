# Corpus Bone

Bone turns a plain-text `.bone` document — dimensions, curves, parts, and materials — into a GLB model.

![Two green desk lamps at the same scale, with a low elbow on the left and a high elbow on the right.](https://media.vespuc.ci/v1/bone/lamp.png)

*Only `rise` changes, from 100 to 480 mm. The base stays put while the hinge and shade rise together. Both style C models were rendered in Blender at the same scale.*

The same document exports in style **A** (Stylized) or style **C** (Photorealistic, with embedded PBR textures); these are style names, not image-quality guarantees. Adding a part or a new object needs no recompilation.

## Quick Start

Use the macOS arm64 build of **Blood 0.0.22** and Clang. Extract the SDK as a unit so `blood`, `share/` and `std-store/` stay together. Put the extracted directory on `PATH`. From the repository root, confirm `blood -V` reports `0.0.22`.

```sh
mkdir -p out
blood -V
blood load .
blood check
blood lint
blood build --release -o out/csbone
./out/csbone --version
```

Produce your first model:

```sh
./out/csbone export examples/lamp.bone C out/lamp.glb
```

Expect `out/lamp.glb` (31 parts for the lamp) and one JSON line on stdout reporting the style, parts, triangles, and bytes written. No paid app, account, LLM, GPU, network, or viewer is needed to run the built CLI. `export` never overwrites an existing file — if the target exists, choose a new name. Everything under `out/` is generated output and stays out of Git.

### Try a small edit

Copy the lamp, raise one dimension, and export the copy to a new file:

```sh
sed 's/rise = 228mm/rise = 300mm/' examples/lamp.bone > out/lamp-taller.bone
./out/csbone export out/lamp-taller.bone C out/lamp-taller.glb
```

`rise` is the height of the elbow (hinge) anchor above the root, derived as `root.y + rise`. Raising it from 228 mm to 300 mm moves the hinge **+72 mm**; the upper arm, head, shade, and cable follow, while the base stays exactly where it is. Verified effect: overall height (Y-max) grows from 0.421 m to 0.493 m in style A and from 0.417 m to 0.489 m in style C.

## Automation

After building, run this from the repository root with fresh output paths. The client edits the document; Bone does not repair it. The first `check` writes no model. The second deliberately puts the first enamel paint factor outside `0..1`.

```sh
./out/csbone --version
./out/csbone --help
./out/csbone check examples/lamp.bone C
sed 's/enamel = 0.026,/enamel = 1.5,/' examples/lamp.bone > out/bad.bone
./out/csbone check out/bad.bone C || test "$?" = 2
sed 's/enamel = 1.5,/enamel = 0.026,/' out/bad.bone > out/fixed.bone
./out/csbone check out/fixed.bone C
./out/csbone export out/fixed.bone C out/fixed.glb
```

Help and version are plain text. On success, `check` and `export` return 0 and print JSON on stdout. Inspect `parts`, `triangles` and `bytes_written`; open `out/fixed.glb` to verify the model. The bad input returns 2, with empty stdout and an `E_DOCUMENT` JSON error on stderr pointing to the paint line. File errors return 1. Restoring `0.026` changes only that factor. The dimension edit above is independent: the upper arm follows the hinge while the foot stays fixed.

### Inspect fields without writing a model

```sh
./out/csbone inspect examples/lamp.bone C
./out/csbone inspect examples/lamp.bone A
./out/csbone inspect examples/armchair.bone C
```

`inspect MODEL A|C` validates the whole document like `check`. On success it prints one JSON line with `schema_version: 1`, `style`, `revision` and `fields` in declaration order. There is one entry per effective `param` and one per explicit `anchor` coordinate. Generated part endpoints and inline geometry arguments are not fields.

- `name` identifies the logical field. `definition_id` identifies the active definition within the document, independent of line numbers. For example, `rod` resolves to `param:rod` (5 mm, `style_override: null`) in C and `style:A:rod` (7 mm, `style_override: "A"`) in A.
- `source.line` is one-based. `[source.start_byte, source.end_byte)` is the zero-based UTF-8 byte span of `expression` in the original file, excluding surrounding whitespace. Match spans to the exact input revision; inspect again after changes.
- `value` and the inclusive `bounds.min` / `bounds.max` use the same normalized `unit`: `mm` for `kind: "length"`, `deg` for `angle`, `""` for `scalar`. `bounds` is the intersection of evaluated `range` declarations, or `null` if none apply. Changing `arm` or `allowance` changes the armchair's `width` bounds.
- `editable` identifies a literal parameter or style override, not a guarantee that a new value will validate. Expressions and all anchor coordinates are read-only. For example, `anchor:elbow.y` reports `root.y + rise`, `computed: true` and a value of 285 mm. `inspect` never edits the source.

### Edit one parameter into a new document

`edit MODEL A|C REVISION DEFINITION_ID VALUE NEW.bone` uses the `revision` and active `definition_id` from `inspect`. For example, with `jq` and fresh output paths:

```sh
rev=$(./out/csbone inspect examples/lamp.bone C | jq -er .revision)
./out/csbone edit examples/lamp.bone C "$rev" param:rise 300mm out/raised.bone
./out/csbone inspect out/raised.bone C

rev=$(./out/csbone inspect examples/lamp.bone A | jq -er .revision)
./out/csbone edit examples/lamp.bone A "$rev" style:A:rod 9mm out/thicker-a.bone
```

The revision covers the exact source bytes (`blake3:` plus lowercase hex), including comments and line endings. Bone resolves the target against that snapshot and style. A base parameter can affect both styles; an override targets just its own declaration. Supply one numeric literal of the same kind (`30cm` also works for `rise`), not an expression. Only the literal's byte span changes.

Bone validates the full candidate in the requested style before publishing it to a new path. Success returns `schema_version`, `style`, `definition_id`, `source_revision`, the output `revision` and `bytes_written`. Inspect the new file before the next edit. A stale revision (`E_REVISION`), inactive definition (`E_FIELD`), read-only field (`E_READ_ONLY`), invalid value or failed document check returns 2. Existing destinations, including the input, return 1 (`E_EXISTS`). Neither operation overwrites a file.

### Compact context for a client

```sh
./out/csbone rules on cylinder rotate
./out/csbone context examples/lamp.bone C param:rise anchor:elbow.y
./out/csbone context examples/armchair.bone A param:width param:arm
```

`rules TOPIC...` returns selected syntax and prerequisites once, in dependency order. Use lowercase declaration, shape or operation names from the syntax reference. For example, `on` includes `machine` and `face`; `skin dent` includes the shared `local` operation rules. Unknown topics fail with `E_TOPIC`. The command does not read a model.

`context MODEL A|C DEFINITION_ID...` validates the model and returns its style, revision and only the requested field records, without paths, comments or expression text. Pass 1–16 distinct active IDs from `inspect` in the desired order. Unknown, inactive or repeated IDs fail with `E_FIELD`. JSON over 16,384 bytes fails with `E_CONTEXT_LIMIT` instead of returning a truncated graph.

- `inputs` lists direct references to active parameters and explicit anchor coordinates. `downstream` lists transitive dependents among these fields. `uses_base` marks an override reading its own hidden base, not a cycle. Hidden expressions, part endpoints, projections and mesh effects are outside this graph.
- `bound_inputs` and `constrains` list direct range references in each direction when present. A limit change does not by itself change a value.
- Treat dependencies as context, not additional edit targets. Use the same `edit` command for a manual or suggested literal. The client must bind the revision and style, authorize the requested ID and choose a fresh path. Neither command calls a model or runs a queue.

### Discover material bindings

```sh
./out/csbone bindings examples/armchair.bone C
./out/csbone bindings examples/armchair.bone C paint:upholstery
```

`bindings MODEL A|C [paint:NAME]` is read-only. JSON `schema_version: 1` lists only paints used by a primitive. Persist `slots[].id` within the document lineage, not array positions, texture names or material indices. The optional selector matches one ID exactly. A missing, renamed or unused paint returns `E_SLOT` (exit 2, empty stdout); never substitute another slot. A part referencing an undeclared paint fails document validation.

- Run discovery and export on the same immutable input. Store `revision` (as in `inspect`) and `style` alongside the export; the GLB carries neither. Compare `style` with the export report and `generator` with GLB `asset.generator`. Rediscover after edits. Check `slots[].material` against the GLB material name (`paint`) and each `uses[]` entry against the node and mesh names (`part`), node → mesh and primitive → material references. All GLB indices are zero-based. Reject stale or mismatched links.
- `paint:upholstery` targets `seat.cushion` and `back.cushion`, not `paint:welt` or `paint:wood`. Paints can share images: do not overwrite a shared image to change one slot. Neither `boneRegions` nor `boneQuadOwners` creates paint slots.
- `texcoord` identifies the exported UV set. `u_direction` and `v_direction` describe the glTF shading frame per vertex, including mirrored handedness. For geometric derivatives use indexed `POSITION` and `TEXCOORD_0`, not a single world direction for an entire curved part.
- `uses[].charts` partitions the primitive's index stream. `first_index` and `index_count` count index elements, not bytes or triangles. Charts describe scale, **not** separate material assignments.

| `scale` | Meaning of `u_mm_per_uv` and `v_mm_per_uv` |
| --- | --- |
| `exact` | Planar faces of a zero-bevel box, up to float32 rounding. Walnut uses 480 and 96 mm/UV respectively. |
| `approximate` | Radial `upper_crown` and `lower_crown`: distances projected on `projection_u` and `projection_v` (placed unit vectors). Surface paths can be longer. |
| `unknown` | Both values are `null`. Includes rolled edges, piping and beams. No implied fallback. |

For each supported axis, multiply UV by `mm_per_uv / repeat_mm`. The armchair seat crown uses 32 mm/UV on both axes: a 40 mm repeat needs a factor of 0.8 even after `edit` changes `param:width` from `820mm` to `960mm`. More repeats fit across the wider crown. This is a projected repeat, not a guarantee of uniform distances over folds or an entire primitive. Studio handles texture assignment, channel mapping, color changes and packaging.

## Limits

Bone is a document-to-GLB exporter, not an interactive editor, project manager, or production queue. Both `edit` and `export` refuse to overwrite existing files. They publish through a temporary file in the target directory, so that directory must support hard links. The full document syntax, geometry reference, and detailed scope follow below; they are the contract `check` validates against.

## License

MIT — see [LICENSE](LICENSE).

---

## Document syntax

Examples: [radio](examples/radio.bone), [scooter](examples/scooter.bone), [lamp](examples/lamp.bone), [weekender](examples/weekender.bone), [curtain](examples/curtain.bone), [espresso](examples/espresso.bone), [bracket](examples/bracket.bone), [armchair](examples/armchair.bone), [seat](examples/seat.bone), [bottle](examples/bottle.bone)

```text
model Stand
param height = 18cm
param radius = 5mm
style A radius = 8mm
paint brass = 0.82, 0.46, 0.16, 0.78, 0.27
part foot brass = cylinder 50mm, 12mm
part post brass = cylinder radius, height | at foot.end
part knob brass = sphere 12mm | at post.end
```

- One statement per line. The first line is `model Name`; blank lines and lines starting
  with `#` are skipped. Names start with a letter or underscore and contain ASCII letters,
  digits, and underscores; only part names may contain dots (e.g. `leg.front.left`).
  Define before use. Axes are right-handed, Y up. Document limit 64 KiB, statement 2048
  bytes, expression 1024 bytes. Validate with `check`; give `export` a new file name.
- `param`: units `mm`, `cm`, `m`, `deg`, or unitless. Operators `+ - * /`, parentheses,
  `sin` and `cos` (degrees). Put `style A name = value` or `style C name = value`
  immediately below its `param` line; any other statement in between, or a unit-kind
  change, rejects the document. `range name = lo, hi` bounds a value (inclusive); bounds
  may be expressions.
- `paint name [plain|weave|walnut|weave_dyed|walnut_dyed] = r, g, b[, metallic, roughness]`:
  linear 0-1 factors. Omit the last two together for metallic 0 and roughness 0.5.
  `plain` is the default. `weave` and `walnut` are neutral; the
  `_dyed` variants use tinted maps. RGB and roughness multiply the map; `1` keeps the
  map value.
- `part name paint = shape ...`: `box w, h, d[, bevel]`, `cylinder r, h[, bevel]`,
  `sphere r`, `cone rBottom, rTop, h`. Default bevel: 14% (A) or 3.5% (C) of the smallest
  box dimension or the smaller of cylinder diameter and height;
  explicit `0mm` means a sharp edge.
- `profile name = radiusX[, radiusZ]` defines a circle or ellipse. `loft p1:h1, p2:h2, ...`
  joins sections in increasing Y and caps the ends. For one-off sections use a radius or
  `(rx,rz)` instead of a profile name, e.g. `loft 2cm:0mm, (lip,lip/2):50mm`.
- `anchor name = x, y, z` defines a point. `sweep r, start, end` is a straight tube; two
  extra points select a cubic Bezier path with a circular section. Mix point names and
  inline length triples, e.g. `sweep 2mm, root, (root.x,30mm,0mm)`.
- Placement: `| at name` or `| at x, y, z` puts the part origin at the target;
  `| from end` selects the far end. Without `at`, sections and paths keep their own
  coordinates. `| rotate x, y, z` rotates about X, Y, Z in degrees. `| offset x, y, z`
  shifts in world axes. Endpoint coordinates such as `foot.end.y` are usable in
  expressions. Ends are section centers, not bounding boxes.
- `| follow panel.end` binds the start to a previous part's `start` or `end` and
  inherits its placed axes, including reflections. Add three lengths for a local
  displacement, e.g. `| follow panel.end,20mm,0mm,-5mm`. Rotation is relative to
  those axes; `offset` still uses world axes. Choose only one of `at` (position),
  `on` (machine face) or `follow` (endpoint and axes).
- `component name [args...] = shape` defines a component root, e.g.
  `component disk r h = cylinder r, h, h*0.1`, used as `part ring brass = disk 15mm, 3mm`.
  Components cannot nest. `| repeat 3` creates `name_0`, `name_1`, `name_2` with index
  variable `i` starting at 0. `| mirror z` adds a copy with world Z negated, named
  `name_mirror`. Limits: 128 repeats, 512 parts, 1,500,000 vertices.

- Instead of `repeat`, use `| linear count,dx,dy,dz` to step from the first placement
  along the placement axes (before `rotate`). Or use `| arc count,radius` for a full
  circle in the rotated XY plane around the target. Each copy points +Y outward.
  Angles start at +Y and increase toward +X. `| arc 21,26mm,-130deg,130deg` includes
  both ends (at least two copies). Both forms keep `i`, naming, limits and mirroring.

In [radio](examples/radio.bone), edit `width` from `304mm` to `368mm` to spread
the 19 slots without widening a cut. Both knobs and the dial move with the right
edge. Separately, change `tilt` to `4deg` to tip the panel and its controls without
turning the case. The panel's local +Y points out, +Z down.

### Multi-part components

```text
component wheel r = cylinder r,24mm,10mm
member rim cream = cylinder r-10mm,25mm,3mm | at 0mm,-0.5mm,0mm
part rear tyre = wheel 42mm | rotate 90deg,0deg,0deg
part front tyre = wheel 42mm | at 238mm,0mm,0mm | rotate 90deg,0deg,0deg
```

Declare the paints first. Put `member name paint = shape` lines directly after the
component. The root takes the caller's paint. A member uses its own paint and the
component's arguments. `at x,y,z` places its start relative to the root start;
`rotate x,y,z` rotates in root axes. Both default to zero. Members have unique
local names and use built-in shapes only. Apply arrays, reflections and other
placements to the invocation. Every emitted node counts toward the part limit.

`select` lists `one:front` and `one:front.rim` under `group:front`. The child's
`parent` identifies its root. `source` points to the call for instance edits;
`member_source` identifies the member body. `bindings` lists both rim names under
`paint:cream`. A root move carries its members; a member move targets only that
member. Locking `one:front.rim` also blocks any change that would move it indirectly.
In [scooter](examples/scooter.bone), change `wheelbase` from `238mm` to `286mm`:
the front wheel and fender move together while the rear axle stays put.

### Organic surfaces

```text
model Panel
paint cloth = 0.48,0.48,0.48,0,0.8
anchor mid = 0mm,0mm,0mm
anchor normal = 0mm,0mm,1mm
row low = -100mm,-100mm,0mm; 0mm,-100mm,0mm; 100mm,-100mm,0mm
row waist = -100mm,0mm,0mm; 0mm,0mm,14mm; 100mm,0mm,0mm
row high = copy low; 1,1,1; 0mm,200mm,0mm
part panel cloth = skin open,4,low,waist,high; dent mid,normal,65mm,6mm,2
```

- `row` takes 2-64 points in one row, or a named position. `copy` scales on three axes
  first, then translates. `skin open|closed, level, row, ...` joins 2-64 rows of equal
  point count. `closed` needs at least three points per row, wraps each row into a ring,
  and closes both ends with triangle fans from a center point; draw sections that are
  visible from that center. The outward normal is the cross product of the along-row
  direction and the direction to the next row.
- Level 0 is the control net. Each step (at most 6) adds midpoints; interior points
  smooth with 1:6:1 weights in both directions. A row named with a leading `!` (e.g.
  `!waist`) smooths across but does not drift toward neighboring rows, so its two sides
  keep separate normals. The first and last row centers are `start` and `end`.
- `pleat clothWidth, length, opening, halfWaves, edge, holeRadius, variation, seed`
  builds an open sheet. Half-waves 2-32, variation 0-1. Hole radius 0 cuts no edge.
  Opening at most 95% of width. Edge allowance must exceed hole radius; length at least
  four times the edge allowance. Fold depth is solved per section from true 3D path
  length; hole and hem treatment run afterward. This is not a cloth simulation.
- `skin` and `pleat` accept up to 48 trailing operations separated by `;`:
  `op center, axis, radius, strength, falloff[, end[, seed]]`. Center, axis direction,
  and end are `anchor` names. The influence domain is computed from the first shape;
  operations apply in order. Falloff 1-12, seed integer 0-1000000; each gather can use
  its own seed.
- `inflate` and `dent` push along the axis in opposite directions; `stretch` pulls the
  two sides of the center plane apart. Strength is a length in all three. `pinch`
  moves toward the axis, `flatten` toward the plane (0-1). `twist` rotates, `bend`
  bends toward the end direction (angle). `fold` makes one crease between two points;
  `gather` makes seed-varying folds (signed length). Excessive effects can invert the
  surface; `check` does not search for all self-intersections.
- Paint on an open sheet is double-sided in the GLB. Give closed parts a separate paint
  if you do not want that. UV coordinates locate points on the net; they are not a
  physical texture scale.

Try it: in `examples/weekender.bone` set `fullness = 70` to `25`. The base stays on the
ground while the top collapses and folds deepen. In `examples/curtain.bone`, keep
`cloth = 300cm` and set `span = 200cm` to `100cm`: ring spacing narrows and the excess
cloth goes into deeper pleats. `side` gathers left (-1), center (0), or right (1). Both
styles use the same sampling density. These are gray-geometry examples; texture authoring
is outside this package.

### Mechanical parts

```text
part shoe alloy = machine stock base 136mm,12mm,84mm; cut recess 34mm,8mm,9mm,30mm,9mm,28mm | face pad recess top | rotate 0deg,14deg,0deg
part boss copper = cylinder 11mm,10mm,1mm | on shoe.face.pad
```

- `plate w, h, d, corner[, bottom[, top]]`: rounded rectangle in plan. Bottom defaults
  to `0mm`; top defaults to bottom. Positive bottom/top
  sizes are round radii, negative sizes are 45-degree chamfers, zero is sharp. Absolute
  values must be below the corner radius and sum within the height.
- `shell w, h, d, corner, wall, base, lip`: open-top vessel. Corner radius must exceed
  wall thickness. The two top rounds must fit the wall; base and lip must fit the height.
  `end` is the center of the opening; there is no lid in the middle.
- `form w, len, d, corner, endScale, bend, twist`: sections along a straight or arc axis
  in 64 steps; length is the arc length. End scale 0.1-5, bend +/-180 deg, twist
  +/-360 deg. Positive bend goes from +Y toward +X. The section rotates on its own axis
  first, then follows the arc. `end` is the last section center. For `form` and `shell`,
  equal width and depth with corner radius equal to half the width gives a circular
  section; otherwise the radius must be below half of both dimensions.
- `machine`: `stock name w, h, d` defines the first block; `union`, `cut`, `intersect`
  combine blocks as `op name x,y,z,w,h,d`, where `x,y,z` is the block bottom-face center.
  Operations run in written order in the part's local axes; the result rotates as a
  whole. `start` and `end` refer to the first block. At most 24 blocks including the
  first, 32,768 cells, and 32,768 quads. Solids touching only along an edge or a point
  are rejected. For a row of axis-aligned cuts, append `linear count,dx,dy,dz` to
  the cut, e.g. `; cut slot -99mm,-1mm,0mm,5mm,5mm,94mm linear 19,11mm,0mm,0mm`.
  The first cut is at the written position. Each copy steps in stock axes and counts
  toward the block limit. Use `slot_0` through `slot_18` as region names.
- Only `machine` parts have named faces. `face alias region direction` records the center
  and direction of the single rectangle face remaining after the operations.
  `on shoe.face.pad` moves the part origin to that face center and aligns local +Y with
  the face outward normal; `rotate` then applies in that local frame. `at` tracks
  position only. On coincident planes, the operation that actually forms the boundary
  owns the face. Directions: `top`, `bottom`, `front` (+Z), `back`, `left`, `right`,
  relative to the local outward normal. If a face is split or gone, no connection is
  guessed. In `examples/bracket.bone` the pocket, size, and rotation can change while the
  copper part stays seated on the face. GLB node `extras.boneRegions` lists region names
  and `extras.boneQuadOwners` the region index of each triangle pair; identity is the
  name, not the array position. A name with no remaining face is an error.
- Boolean operations cover only axis-aligned rectangular blocks in local axes. There is
  no cutting between arbitrary meshes, no general contact or self-intersection solving,
  no arbitrary planar extrusion and no B-rep output. Material mapping
  follows surface type; physical texture scale is not preserved on every surface.

Espresso edits: in `examples/espresso.bone`, change `width` from `286mm` to `334mm` and
the side panel with its gauge shift right while the brew group and cup stay in place.
Changing `style A knob = 22mm` to `20mm` changes only the A steam knob and its mark.
Set `angle` to `-46deg` to swing the handle. Append a medallion at the handle tip:

```text
part medallion ink = cylinder 7mm,1mm,0.3mm | at heel.end | rotate 90deg,angle+7deg,0deg
```

### Curved surfaces and connections

`revolve radius:y, ...` turns a section around Y. Use 2–64 length pairs with
positive radii. The last Y must exceed the first; intermediate heights can
rise, level off or fall. Both ends close to the axis. The section, including
these caps, cannot cross or double back on itself. `start` and `end` are the
two cap centers. A hollow cup, for example:

```text
part cup clay = revolve 30mm:0mm, 40mm:80mm, 36mm:80mm, 26mm:5mm
```

For an open vessel, trace the outside up, cross the lip, then return down the
inner wall. In [vase](examples/vase.bone) the second cap is the floor at 12 mm,
not the lip at 228 mm. Change `belly` from `76mm` to `92mm` to widen the body
without moving the foot or changing the mouth.

- `contour name = width, depth, exponent, height, sink` defines a closed 256-point
  superellipse in XZ. Exponent 1-32. Y is `height - sink * cos(4t)`.
- `meridian name = bottomY; ...; rim; ...; topY` joins four cubic Bezier curves around a
  shared `rim` contour. Write five control points per side, separated by `;`, each as
  `scale, offset, y, share`. Horizontal radius is `scale * local radius + offset`;
  height is `y + share * contour height`. Scale and computed radius must not be
  negative; share is 0-1. See `examples/seat.bone`.
- `radial contour, meridian, bulge` weaves a surface pole to pole; bulge 0-1.
  `loop contour, r, ratio` wraps the same curve in a tube; the tube center shifts
  outward by the given fraction of r (0-1). `start` and `end` of a closed tube meet.
- `beam first, last, axis, w, d, corner[, firstScale, lastScale[, arcPoint[, turn[, band]]]]]`
  builds a prismatic beam. First and last points must increase along the chosen axis
  (`x`, `y`, or `z`). The arc point is the mid-section offset perpendicular to the axis.
  Turn rotates the section; band orients texture along the edge.
- `| from high` binds the point `(0, Y, 0)` of the local highest-Y plane to the target.
  `project name = contour, meridian, angle, dx, dy, dz, share` projects the single
  section at the nearest sampled angle along the given direction. When computing
  `name.min` and `name.max`, the share of neighboring contour points is included. Bulges
  are excluded. This is not a collision test.

## Editing the armchair

All parts and their relationships are in `examples/armchair.bone`; use
`examples/seat.bone` for the single seat. The legacy `width_mm = 820` form is no longer
read: keep old documents and move the values into the `param` lines at the top of the new
examples, with units.

| Field | Example | Meaning |
|---|---|---|
| `width` | `820mm` | Outside width. Set `960mm` to widen. |
| `arm` | `78mm` | Widest arm section (68-100 mm). |
| `height` | `430mm` | Floor to seat top (400-480 mm). |
| `depth` | `570mm` | Seat depth at the seam line (520-650 mm). |
| `rake` | `12deg` | Back tilt from vertical (10-15 deg). |

The armchair has 20 parts. Its seat seam width is `width - 2*arm - allowance`. In the
single seat, `width` and `depth` measure the seam line directly (320-1000 mm). To thicken
only the A seat welt, change `style A radius = 7mm` to `10mm`; the back welt uses
`backRadius`.

Add a button to the back cushion by appending to the armchair document. The button base
follows the cushion top pole even when the back angle changes:

```text
part button wood = cylinder 27mm, 8mm, 3mm | at back.cushion.end | rotate 90deg-rake,0deg,0deg
```

## Running

`check` computes sections and triangles and writes no file. `export` runs the same
validation, then writes a new GLB. On success, stdout carries one JSON line; on failure,
stderr carries a code and message. Exit codes: 0 success, 1 file error, 2 invalid input
or geometry. `bytes_written` is the number of bytes written; it is 0 for `check`. Output
goes to a temporary file in the target directory first, then claims the target name with
a hard link, so the target directory must support hard links. An existing target is never
overwritten (`E_EXISTS`).

`check` and `export` report `style`, `parts`, `triangles` and `bytes_written`. All commands keep `code` and `message` on failure. Use the code, not the human-readable message, for control flow. A message can include a local path. File errors (`E_IO`, `E_EXISTS`) and stale revisions (`E_REVISION`) need local handling, not a model retry.

Document and edit errors can also carry `detail`. Only available fields are included. `line` is one-based; `source` uses the byte offsets described under `inspect`. For example, an out-of-range paint factor returns `E_DOCUMENT` with `definition_id: "paint:enamel"`, a `channel` such as `"metallic"`, the original `input`, evaluated `actual`, `actual_kind`, `expected_kind` and `bounds`. Numeric values use mm, degrees or unitless scalars. `E_RANGE` points at the range declaration, not necessarily the parameter line. A diagnostic ID locates the problem; it does not grant edit permission. During `edit`, a rejected replacement points to the original field; validation errors in the new document refer to the candidate.

## Scope

`src/profile.blood` holds dimensions and shared bounds, `src/mesh.blood` surface sections
and welts, `src/sweep.blood` skeleton profiles, `src/glb.blood` packing of
meter-converted geometry. The single-seat GLB contains two separate closed parts,
`seat.cushion` and `seat.piping`; the partial embedding between them is intentional. The
core uses only the Blood standard library.

`src/uv.blood` computes texture coordinates and tangents, `src/material.blood` produces
color, normal, and roughness maps, `src/png.blood` encodes them in memory. The GLB file
embeds all textures.

`check` audits turning radius, triangle orientation, UV area, and tangents; it produces
no PNG. At UV seams, one position may correspond to several drawing vertices.

[Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md)
