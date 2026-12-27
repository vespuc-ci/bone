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

## Choose your next step

- **Write a model:** `./out/csbone rules cylinder rotate` returns the syntax and prerequisites for those operations.
- **Change the upholstery:** [bind a local material](MODELING.md#replace-the-upholstery) to both cushions without changing the piping.
- **Trace a dimension:** `./out/csbone context examples/lamp.bone C param:rise` shows what depends on `rise`.
- **Validate without exporting:** `./out/csbone check examples/lamp.bone C`. Read JSON on stdout on success. On failure, use `code` from stderr. Exit 1 means Bone couldn't read the model or write the requested output. Exit 2 means invalid input or geometry, a missing or invalid material reference, or a bake or cache failure.

[Modeling guide](MODELING.md) · [Examples](examples/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT license](LICENSE)
