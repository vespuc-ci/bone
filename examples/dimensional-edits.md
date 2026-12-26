# Dimensional edit checks

Use `csbone 0.6.0-dev.5a`, style C. Export the original first, then edit a copy of each example. Reopen the files at the same scale, camera and lighting within each pair. Compare a gray material override with a shaded view. Do not frame each object independently.

| Example | Edit | What to compare |
| --- | --- | --- |
| `radio.bone` | `width` 304 → 368 mm; separately `tilt` 0 → 4 deg on the original | The grille widens. The dial and two knobs retain their diameters. Check how the controls sit on the tilted panel. |
| `scooter.bone` | `wheelbase` 238 → 280 mm | The front wheel and fender move 42 mm together. The rear axle and wheel diameters stay fixed. Inspect tire clearance from the side. |
| `vase.bone` | `belly` 76 → 90 mm | The maximum diameter grows from 152 to 180 mm. Compare the lip and opening from above; check the foot and unchanged height from the side. |

For example, from the repository root with a fresh output directory:

```sh
out=$(mktemp -d out/vase.XXXXXX)
./out/csbone export examples/vase.bone C "$out/base.glb"
rev=$(./out/csbone inspect examples/vase.bone C | jq -er .revision)
./out/csbone edit examples/vase.bone C "$rev" param:belly 90mm "$out/wide.bone"
./out/csbone export "$out/wide.bone" C "$out/wide.glb"
```

Compare indexed vertices in millimetres. Matching bounding boxes alone do not prove an open mouth or clearance.
