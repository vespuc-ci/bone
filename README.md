# Corpus Bone

Bone turns a plain-text `.bone` model into a GLB. Change a dimension and the parts attached to it move together.

![Two green lamps at the same scale, with a low elbow on the left and a high elbow on the right.](https://media.vespuc.ci/v1/bone/lamp.png)

*Only `rise` changes, from 100 to 480 mm. The base stays put. Both lamps use style C and were rendered in Blender at the same scale.*

## Build

Use Blood **0.0.22** and Clang. Keep `blood`, `share/` and `std-store/` together and add the SDK directory to `PATH`. Run from the repository root:

```sh
mkdir -p out
blood -V
blood load .
blood check && blood lint && blood build --release -o out/csbone
```

## Raise the lamp

Export the [desk lamp](examples/lamp.bone) in style `C` (photorealistic) or `A` (stylized). Bone runs offline without Blender or a GPU.

```sh
./out/csbone export examples/lamp.bone C out/lamp.glb
```

Use `inspect` to get the current revision and identify the editable field. This example uses `jq` to read the JSON.

```sh
src=examples/lamp.bone
rev=$(./out/csbone inspect "$src" C | jq -er .revision)
./out/csbone edit "$src" C "$rev" param:rise 300mm out/raised.bone
./out/csbone export out/raised.bone C out/raised.glb
```

Compare the two GLBs. The sample starts at 228 mm, so the hinge and shade rise 72 mm. The base and source file stay unchanged.

`edit` and `export` require fresh paths on a filesystem that supports hard links. If the source changes, inspect it again before editing.

To change several values together, pass up to 16 distinct ID/value pairs from the same inspection. Bone checks the final model, not the intermediate steps. If any change fails, it writes no file.

```sh
./out/csbone edit "$src" C "$rev" param:rise 300mm param:reach 290mm out/extended.bone
```

A single edit returns `definition_id`; a multi-edit returns `definition_ids` in request order.

## Open an exported GLB

`export` writes a self-contained, static **glTF 2.0** binary. PNG images are embedded; the GLB needs neither the `.bone` source nor external texture files. Bone uses Y-up metres in the export, rather than the source's millimetres.

Discover the portable assembly before exporting:

```sh
./out/csbone select examples/pivot_fan.bone C | jq '.frames[] | {key,parent}'
./out/csbone rules export
```

Each `select.frames` key names a GLB node. Mesh nodes come first to preserve the node indices reported by `select` and `bindings`. Meshless frames, component mounts and sockets follow in frame order. Follow `children` from the scene roots rather than inferring parents from array order or dotted names.

Each node has a transform local to its parent, and mesh vertices are local to their owning frame. In `pivot_fan`, rotating `pivot` moves the head without moving the pedestal. Mirrored frames can have negative-determinant matrices; an importer must preserve that reflection.

This is an editable node hierarchy, not an animated or parametric asset. It contains no animation, skinning, constraints, physics, cameras, lights or embedded Bone source. Change the `.bone` model and export to a fresh path to regenerate it.

Materials use core glTF metallic-roughness PBR: base color, metallic and roughness factors or maps, normal and occlusion maps, UV set 0, tangent frames and `doubleSided` when required. Bound materials can also emit `KHR_materials_transmission` and `KHR_materials_ior`. Other material extensions and models—including clearcoat, sheen, specular, volume, iridescence and unlit—and alpha cutout or blending are not exported. An importer without the optional transmission or IOR extensions can still read the core asset, but those optical effects will differ.

- **Tested compatibility:** Blender **4.5.3 LTS**, importing [console_table](examples/console_table.bone) and [pivot_fan](examples/pivot_fan.bone) in style `C`, including geometry, scale, orientations, hierarchy, pivots, UVs and embedded material assignments.
- **Intended, not individually tested:** other glTF 2.0 importers. Check mirrored transforms and optional extension support in the target application.

## Check a mesh before export

Keep the style fixed. Compare the same [pawn](examples/pawn.bone) at two densities:

```sh
./out/csbone quality examples/pawn.bone C --contact stem:collar
./out/csbone quality examples/pawn.bone C --mesh compact --contact stem:collar
./out/csbone export examples/pawn.bone C out/pawn.glb --mesh compact --max-triangles 4500
```

`check`, `quality` and `export` default to `--mesh full`. `compact` halves angular samples on cylinders, cones, spheres (also latitude), radius lofts, revolutions and round sweeps. It keeps profile rows, path stations, placements, paints and texture resolution. Other generators stay fixed. Curves can look faceted and tight fits can change: check the chosen mesh. `--max-triangles N` rejects a count above N before baking or publishing, even on a cache hit. It never picks a preset for you. The pawn needs 8,960 or 4,480 triangles; below that, simplify the recipe or raise the limit.

`quality` reports indexed triangles and vertex records without resolving material files. Use `check` separately for materials. Inspect `parts[].guidance` alongside the counts: a boundary may be an intentional opening. `coverage` gives the seam weld tolerance, edge, normal, tangent and corner shading checks. Invalid geometry can still fail before reporting. This is not a self-intersection, printability or appearance guarantee.

`--contact FIRST:SECOND` names one pair expected to touch, using the exact names from `check`. Read `expected_contact` and `contacts.pairs[0]`, not just the exit code: findings are advisory. Its observed status and outcome can differ from generic `feature ... contact` evidence, which may remain unchecked. A named `projected_gap_mm` is signed along `axis_world`, not penetration depth or a general surface distance. Other pairs have no declared intent; an overlap might be a deliberate insertion. `isolated` means a part's bounds are clear of every other part; a bounds gap is only a lower bound. Overlapping bounds alone never establish contact. For a repair and mirrored-instance check, run `csbone rules evidence`.

For example, save this as `out/joint.bone` and run `./out/csbone quality out/joint.bone C --contact foot:post`. Set `gap` to `-2mm` for overlap, `2mm` for separation, then `0mm` to restore contact.

```text
model Joint
param gap = 0mm
paint enamel = 0.2,0.4,0.5
part foot enamel = box 40mm,10mm,40mm,0mm
part post enamel = box 10mm,50mm,10mm,0mm | at foot.end | offset 0mm,gap,0mm
```

Pair checks use triangle projections (0.01 mm tolerance per axis) and ray parity for containment in apparently closed meshes. A crossing or coincident same-facing area counts as overlap, not a penetration depth. Open surfaces, shared boundaries or exhausted budgets can leave `unchecked` results. The requested pair runs first. Up to 64 pairs are listed, with 65,536 tests per pair and 1,000,000 overall. `unchecked_pairs` includes omitted candidates. Inspect unresolved joints in section; they are not passes.

## Cut an angled port through a rounded case

```sh
./out/csbone rules boolean cut union intersect
./out/csbone quality examples/b5-60-through.bone C
./out/csbone select examples/b5-60-through.bone C
./out/csbone export examples/b5-60-through.bone C out/angled-port.glb
```

`volume` declares a hidden `box`, `cylinder`, `cone` or `sphere`. Rotate it in XYZ order about the document origin, then offset it. `volume result = cut left,right` subtracts one earlier volume from another. `union` adds their occupied volumes; `intersect` keeps their overlap. A result can be used again on either side. `part body casework = boolean port` emits one closed mesh; the required part paint does not replace the source paints. A cut wall or pocket floor inherits the cutter's paint. Solid parts use plain paints without external material bindings.

In [the through port](examples/b5-60-through.bone), edit `param:drill_x` from `-15mm` to `-7mm` to move the bore without moving the housing. In [the blind pocket](examples/b5-60-pocket.bone), `param:floor_y` controls the cutter cap inside the stock. See [union](examples/b5-60-reuse-union.bone) and [intersection](examples/b5-60-reuse-intersect.bone) for a bored block reused against a cylinder.

`body.start` and `body.end` keep the left operand's frame. `select` lists `body.source_0_start`, `body.source_0_end`, and so on, in left-to-right leaf order, even when a leaf has no surviving faces. These are construction frames, not snapped surface points. The GLB mesh node records that order in `extras.boneSolidRegions`; each primitive has a `boneOwner` index and `boneSource` name. `quality` checks the combined boundary, not the individual material slices.

This is a bounded operation on tessellated solids, not on open sheets or arbitrary imported meshes. It uses full sampling for operands even in `--mesh compact`. The modelling tolerance is `0.000001mm`; float32 GLB precision can reject larger features. Empty intersections and fully removed cuts fail; disjoint unions can produce separate closed shells. Coincident exterior faces keep the left source; a face contact can join, but a solid union that touches only along an edge or point fails. Use `machine` for axis-aligned block stock and `panel` for section-based pockets and through cuts.

## Attach trim and a stud to a shaped panel

Save this as `out/flap.bone`. Change the dent depth from `4mm` to `8mm` and compare the stud's socket in `select` before and after.

```text
model Flap
paint cloth = 0.1,0.2,0.3
paint trim = 0.8,0.5,0.2
row low = -60mm,0mm,0mm; 60mm,0mm,0mm
row high = copy low; 1,1,1; 0mm,80mm,0mm
anchor spot = 30mm,40mm,0mm
anchor axis = 0mm,0mm,1mm
part flap cloth = skin open,4,low,high ; pair x vary 7,0.2 dent spot,axis,30mm,4mm,2 | pin stud 0.75,0.5
part button trim = cylinder 4mm,2mm | follow flap.stud
part seam trim = tape flap,0,0.3,1,0.3,2mm,1mm,32
```

```sh
./out/csbone rules skin pair vary dent pin tape
./out/csbone select out/flap.bone C | jq '.frames[] | select(.key == "flap.stud")'
./out/csbone export out/flap.bone C out/flap.glb
```

`pair x` applies the dent, then its reflection across local `x=0`. Both share one seeded strength reduction of up to 20%. Overlapping strokes act in sequence, so the result need not be symmetric.

Pins and tape use column and row fractions of the deformed grid, not distances. `follow` turns the stud with the surface normal; `at` takes only the position. Only the bottom center of each tape sample is guaranteed to touch. Use more steps on curves and narrower trim across folds. Check for intersections; Bone doesn't simulate cloth or collisions.

- **[Weekender](examples/weekender.bone):** Edit `control:fullness`, `control:hollowDepth` or `control:shoulderFold` separately. Check the webbing and seams against the bag and the handle ends against their pins.
- **[Curtain](examples/curtain.bone):** Set `control:accessory` to `1` for the clasp. Change `param:cloth` to `360cm` at the same `200cm` span. The clasp follows the crest while the rail stays put.
- **[Fairing](examples/fairing.bone):** Change `control:rake` or `control:roll` to bend or twist the cowl. The edging and four fasteners follow it. Change `control:seed` to vary the paired cheek dents.

## Reuse a source-only section module

Use the same computed section in the [panel](examples/b5-62-panel.bone) and the [swept rail](examples/b5-62-rail.bone). Both import [sections](examples/b5-62-sections.bone); the [knob](examples/b5-62-knob.bone) uses a second helper defined in that same `.bone` file. No engine patch or network access is needed.

```sh
./out/csbone rules import function section extrude sweep
./out/csbone check examples/b5-62-panel.bone A
./out/csbone check examples/b5-62-rail.bone A
./out/csbone check examples/b5-62-knob.bone A
```

Package the consumer and all imported `.bone` files together with their relative paths intact. Imports resolve relative to the including file, within the consumer's project directory; absolute paths, `..`, cycles and missing files are rejected. Libraries are loaded depth-first once per normalized path. Their definitions share a unique-name space with the consumer: duplicate names are errors. Definitions must precede use. Imported functions see their own formals and locals, not consumer parameters, and may call functions from their own file or explicitly imported dependencies that precede the call. A sibling imported only by the consumer is not an implicit dependency. Pass dimensions as arguments. Component libraries retain their existing declaration-time behavior.

At most 32 distinct library files and 65,536 imported file bytes may be loaded. The sum of normalized import-path byte lengths is limited to 65,536, including repeated import statements. Function work, vertex, slot and depth limits apply cumulatively per document; see `rules function`. Inspect after changing any dependency: the project revision includes the imported paths and contents. A cached export uses the same dependency snapshot for its geometry key. Edits to a new directory require identical dependencies there, and never modify the original module. The GLB is self-contained output, not editable source; distribute the `.bone` files separately when recipients need to regenerate it.

## Select a rim or inspect a region

```sh
./out/csbone rules feature evidence
model=examples/b5-59-indexed-panel.bone
./out/csbone feature "$model" C group:plate instance
./out/csbone feature "$model" C one:plate_0_mirror list
./out/csbone feature "$model" C one:plate_0_mirror loop:panel.through:keyway:0 --mesh compact
./out/csbone feature "$model" C one:plate_0 face:+z
./out/csbone feature "$model" C one:plate_0 seat face:+z 0,20,12,10
./out/csbone feature "$model" C one:plate_0 seat face:+z 56,0,12,10
./out/csbone feature "$model" C one:plate_0 opening loop:panel.through:keyway:0
./out/csbone feature "$model" C one:plate_0 silhouette +z
./out/csbone feature examples/b5-59-trimmed-sheet.bone C one:screen_mirror opening loop:sheet.trim:inlet:0
```

A loop key identifies a producer, a source name and a zero-based repeat within that operation. Use it together with the exact `one:NAME` scope, style and reported revision. A second operation with the same producer and source name is ambiguous; give it a distinct name. A removed instance or loop is an error. `face:+z` is instead a geometric predicate: it requires one outermost connected planar patch facing world +Z. Split patches fail rather than picking a triangle. Directions can also be given as a nonzero `x,y,z` vector. Feature queries do not edit the source or publish new attachment keys.

To place a rectangular foot at `(u,v)`, use `origin_mm + u*x + v*z` from the returned face frame and align the foot's local +Y with the normal. For the unmirrored plate above, a 90° X rotation aligns the axes. The first `seat` query checks a 12 × 10 mm footprint; the second keeps the centre on the plate but runs an edge past it. The check uses the complete planar patch boundary, including holes; it is not a load or collision check. On a sheet loop, frame Y is the **projection axis**, not a seating normal.

For two exact instances, use `distance one:OTHER` for a lower/upper mesh-surface distance interval, or `contact one:OTHER` for touching, overlap, separation or incomplete evidence. Opening and silhouette grids give sampled ray evidence; a clear grid does not certify continuous clearance. Reports include methods, limits and uncertainty. Use the same `--mesh` and `--max-triangles` options as the export you want to inspect. Output is bounded JSON, not mesh data or an image.

## Choose your next step

- **Write a model:** `./out/csbone rules cylinder rotate` returns the syntax and prerequisites for those operations.
- **Change the upholstery:** [bind a local material](MODELING.md#replace-the-upholstery) to both cushions without changing the piping.
- **Trace a dimension:** `./out/csbone context examples/lamp.bone C param:rise` shows what depends on `rise`.
- **Validate without exporting:** `./out/csbone check examples/lamp.bone C`. Read JSON on stdout on success. On failure, use `code` from stderr. Exit 1 means Bone couldn't read the model or write the requested output. Exit 2 means invalid input or geometry, a missing or invalid material reference, or a bake or cache failure.

[Modeling guide](MODELING.md) · [Examples](examples/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT license](LICENSE)
