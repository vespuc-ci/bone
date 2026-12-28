# Mechanical objects: three static asset trials

These recipes use existing Bone operations. They test recognizable construction and coordinated edits, not working mechanisms. Measurements below are from full style C GLBs, in millimetres. Human visual review is pending.

| Recipe | Edit | Meshes | Triangles | PBR finishes | GLB bytes, before → after |
|---|---|---:|---:|---:|---:|
| [Atlas camera](examples/camera.bone) | `extension` 6 → 22 | 209 | 169,664 | 7 | 7,920,056 → 7,919,156 |
| [Ponte lever press](examples/lever_espresso.bone) | `lift` 0 → 35 | 73 | 72,516 | 8 | 4,329,800 → 4,329,796 |
| [Courier fixed gear](examples/bicycle.bone) | `wheelbase` 1040 → 1100 | 150 | 128,568 | 7 | 6,916,628 → 6,916,604 |

## Replay

Build as in the [README](README.md). Use a fresh directory per run. Substitute `lever_espresso lift 35mm` or `bicycle wheelbase 1100mm` on the first line for the other pairs.

```sh
set -- camera extension 22mm
b=./out/csbone
src=examples/$1.bone
d=$(mktemp -d out/pair.XXXXXX)
rev=$($b inspect "$src" C | jq -er .revision)
$b edit "$src" C "$rev" "param:$2" "$3" "$d/edit.bone"
for f in "$src" "$d/edit.bone"; do
  stem=$d/$(basename "$f" .bone)
  $b check "$f" A
  $b check "$f" C
  $b quality "$f" C > "$stem.json"
  $b export "$f" C "$stem.glb"
done
```

Compare indexed positions by mesh name after applying the complete node transform, converting metres to mm. Use 0.001 mm tolerance for displacements. Each pair kept its part names, triangle count and per-mesh PBR assignments. No external URIs. Blender 4.3 imported all six files with the mesh and triangle counts above. The comparisons use an orthographic camera fixed across each pair, first with neutral material and separately with imported finishes. These are constant metallic/roughness materials, not texture or physical-repeat tests.

## What moved and what stayed fixed

- **Atlas:** The mount ends at Z 24.5. The helicoid starts there and reaches the moving barrel at 45.5 → 61.5. The minimum barrel radius is 18; the convex element stays 3.6 behind the lip. One sleeve changes length, 87 meshes translate +16 Z and 121 stay fixed, including the grip and body. Also tried 0 mm. The window and lens finishes are opaque, not refractive glass.
- **Ponte:** The grate stays at Y 55 and the outlet rises from 130 to 165: 75 → 110 clear. All 16 group and lever meshes move +35 Y; 57 stay fixed. Project grate triangles onto XZ at Z 81.1, sampling X −70 to +70 every 10 with a 0.01 offset. All 15 slots pass; all 14 intervening lands block. Outlet and steam tip inner radii are 4 and 2.5. The basket closes the top of the outlet. This is not a continuous hydraulic circuit or animated linkage.
- **Courier:** Both axle centres remain at Y 342 and both tires reach Y 0. Rear X stays 0; front X advances 60. The top and down tubes reshape, 61 meshes translate and 87 remain fixed. The 32 spokes per wheel reach approximately radius 286.14 at their outermost vertices, deliberately seated inside the rim starting at 285. Cog and chainring share Z 43–49. The chain is a continuous-looking set of runs, not articulated links or meshing teeth. Also tried 1010 wheelbase and independently `post` 140 → 190: only the post, clamp cradle, two rails and saddle move, with the saddle shifting −15.15 X and +50 Y.

Edits to 23, 36 and 1101 mm respectively returned `E_RANGE` without writing output. The six main `quality` reports show zero boundary edges, non-manifold edges, winding mismatches, duplicate or weld-collapsed triangles and shading disagreements. This does **not** certify assembly fit. Default contact checks left 160/218, 26/89 and 702/704 candidate pairs unchecked respectively. In the baseline exports a separate Blender BVH surface check found both saddle rails meeting the saddle, all spokes meeting their rims, the bridge meeting the boiler and head, and the glass meeting the focus ring. Insertions and overlapping joints are intentional; no global collision or manufacturing claim.

## Reproducing two authoring traps

**Placement, fixed in the recipe.** Run `check`, `quality` and `export` in C on this model:

```text
model Chain
paint steel = 0.6,0.6,0.6
part turn steel = form 8mm,304.73mm,8mm,4mm,1,180deg,0deg | at 420mm,181mm,46mm | rotate 0deg,0deg,-90deg
```

The 6,240 triangles are valid but occupy Y −16.997 to 185, not the intended chain path. Starting the same bend at Y 375 gives 177.003 to 379. A mesh check cannot infer the intended ground plane. Likewise, `at` places the start, not the centre: the first tire spanned Z 0–32. Explicitly placing its section at −16 centred it. For the saddle rails, `offset` preserves the sweep's first point instead of snapping it to the seatpost.

**Language limit, separate from the recipes.** Run `check` in C:

```text
model Hub
paint metal = 0.6,0.6,0.6
component wheel = frame
member flange metal = cylinder 29mm,4mm,1mm | at 0mm,28mm,0mm | mirror y
part hub metal = wheel
```

`E_DOCUMENT` on line 4: members allow one local `at` and `rotate` each. The wheel uses two named flanges at Y 28 and −32 instead; their exported axial intervals are [28,32] and [−32,−28]. Repeating the spoke pair on the component call also works. This is a reuse cost, not a blocker for these assets. No engine change is required to replay them.
