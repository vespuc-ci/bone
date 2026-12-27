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

## Choose your next step

- **Write a model:** `./out/csbone rules cylinder rotate` returns the syntax and prerequisites for those operations.
- **Change the upholstery:** [bind a local material](MODELING.md#replace-the-upholstery) to both cushions without changing the piping.
- **Trace a dimension:** `./out/csbone context examples/lamp.bone C param:rise` shows what depends on `rise`.
- **Validate without exporting:** `./out/csbone check examples/lamp.bone C`. Read JSON on stdout on success. On failure, use `code` from stderr. Exit 1 means Bone couldn't read the model or write the requested output. Exit 2 means invalid input or geometry, a missing or invalid material reference, or a bake or cache failure.

[Modeling guide](MODELING.md) · [Examples](examples/) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT license](LICENSE)
