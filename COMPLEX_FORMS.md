# Complex forms: three static asset trials

[Coverage tracker](https://github.com/vespuc-ci/bone/issues/42) · rows 13, 22 and 23. These are technical evaluations, not human visual approvals. All three are editable Bone recipes. The guitar and motorcycle work as static assemblies at object scale. The fastback works as an exterior study; it does **not** solve cut panels or a glazed interior.

| Recipe | Public dimensions in mm (default; tested limits) | Meshes / nodes | C triangles | C bytes | Materials |
|---|---|---:|---:|---:|---:|
| [Acoustic guitar](examples/acoustic.bone) | scale 645; 630–660 · depth 102; 88–116 | 113 / 113 | 101,008 | 5,381,928 | 7 |
| [Roadster motorcycle](examples/roadster.bone) | wheelbase 1420; 1400–1470 | 275 / 277 | 320,692 | 14,132,956 | 12 |
| [Fastback](examples/fastback.bone) | wheelbase 2640; 2550–2790 | 139 / 143 | 187,924 | 9,207,232 | 9 |

## Replay an edit

[Build the CLI](README.md#build). From the repository root, with `jq` and a fresh output directory:

```sh
set -eu
mkdir -p out
out=$(mktemp -d out/forms.XXXXXX)
trial() {
  src=examples/$1.bone
  ./out/csbone check "$src" A
  ./out/csbone check "$src" C
  ./out/csbone quality "$src" C
  rev=$(./out/csbone inspect "$src" C | jq -er .revision)
  ./out/csbone export "$src" C "$out/$1-$2-base.glb"
  ./out/csbone edit "$src" C "$rev" "control:$2" "$3" "$out/$1-$2.bone"
  ./out/csbone export "$out/$1-$2.bone" C "$out/$1-$2.glb"
}
trial acoustic scale 660mm
trial acoustic depth 116mm
trial roadster wheelbase 1470mm
trial fastback wheelbase 2790mm
```

Each edit starts from the original, not the last output. Both styles checked at each endpoint. One mm above each maximum returned `E_RANGE` without writing the requested file. Interior combinations were not exhaustively tested.

## What survived reopening

On Linux x86-64, decoded the indexed C triangles and composed parent matrices in metres before converting to mm. Imported 11 detached GLBs in Blender 4.5.3 LTS: three originals and eight single-control endpoints. Mesh names, parents, triangle counts and material assignments matched; maximum per-mesh world bounding coordinate difference from the independent reader was below 0.001 mm. No external buffer or image URIs. The material definitions remained fixed per recipe. The vehicles use scalar PBR, including **opaque** dark glazing; the guitar embeds three PNGs. Neutral and shaded Cycles views use the same orthographic framing and lights per comparison, showing the default and upper endpoints.

### 13 · Acoustic guitar

- **Neutral:** the unequal bouts, pinched waist, heel and through opening read without paint. The side wall shows straight facets up close. **Shaded:** binding separates the back and top from the ribs; six strings fan out over the rosette. The conspicuous straight grain uses tinted walnut, not a measured spruce finish.
- At X=64, Z=0 a downward ray misses the top and reaches the inside back at Y=−99. At Z=50 it hits the top at Y=0. The narrowest hole radius is 49. Depth 102 → 116 moves the back down 14; 110 meshes including the top and bridge stay fixed.
- Scale 645 → 660 moves the nut and headstock 15, fret 12 moves 7.5, saddle stays at X=−90. For fret `k`, measured centre X agrees with `scale × 2^(−k/12) − 90` within 0.001 across the trials. The 19th fret clears the board end by 2.24 at minimum scale. No string/fret triangle crossings. Not a playable instrument simulation; the heel, inlays and string seats intentionally overlap.

### 22 · Motorcycle

- **Neutral:** the saddle dips into the tank, and the steering head, fin stacks, headers and stays remain distinct. **Shaded:** the light stripe follows the tank, with the seat piping and metal exhaust readable against the dark frame. The visor, cowl and mudguard are thin open surfaces, each with 112 boundary edges; the lamp is not emissive. The shock rings and chain runs suggest mechanisms, not working links or suspension.
- At 1470 the rear wheel and brake move 50 towards −X. The front wheel, fork location and tank stay fixed. Both tyre minima remain at Y=0. At X=1420, Z=0 the front tyre reaches 650 and the guard 671.096. Triangle checks found no tyre/guard crossing. The stays meet the guard, sliders meet the spindle and the rear spindle meets the swingarm. The first swingarm intersected the tyre; the revised arms start at |Z|=94 with radius 24, outside the tyre's 64 half-width. The reopened tyre surfaces meet only their rim channels at all three wheelbases.

- With a fixed 28° tilt, spring rings diverged from the damper axis by 5.79° at 1470. The bounded quadratic now keeps the measured axes within 0.001° on both sides at all three settings.

### 23 · Fastback

- **Neutral:** the wheel openings and roof line survive without paint. **Shaded:** the door and hood strips are visible, but the pillars remain applied bands. The glass is a solid canopy. Door reveals are 6 mm wide tapes, not gaps. At Y=418, Z=0 the grille face is 21 mm ahead of a continuous nose. No airflow path or separate opening doors.
- The 34 body stations lift the lower skin over each wheel. At all three wheelbases the upward ray over each hub clears the tyre by 51.04 before reaching the body. No tyre/body triangle crossings. Floor Y=0. At 2790 the front axle and lights advance 150; roof and tail lights stay fixed. The nose-to-tail span increases from 4329.6 to 4479.6.
- Adding two roof returns reduced roof height above the canopy on the centreline at X=462.1 and 1419.9 from 22.28/28.59 to 11.60/15.27. The roof intersects the cabin deliberately. This is not a continuous, single-piece body shell.

- Moving the mirrors with the front clip lost stalk-to-cabin contact at 2790. Referencing the fixed cabin rail instead keeps both stalks intersecting the body, cabin and mirror housings at all three wheelbases.

### Measurement limits

To check transitions, cast downward rays at Z=0 on each named mesh in isolation. Compare successive chord angles in XY. Maximum absolute change across the three wheelbases: body 6.83° (X −700…3250) and cabin 2.31° (−320…1930) at 10 mm spacing; tank 2.90° (540…1080) and seat 2.59° (−160…525) at 5 mm. These samples do not certify curvature continuity off the centreline.

`quality` reported zero two-face winding mismatches on the originals. Its contact budget left 183/233 guitar, 1146/1147 motorcycle and 459/480 car candidate pairs unchecked. For example, `quality examples/fastback.bone C --contact body:wheels_1.rubber` stops at 65,536 triangle tests for that pair. The specific surface checks above used separate triangle BVHs on the reopened meshes. A surface intersection confirms neither a good fit nor clearance elsewhere. No global collision, containment or watertightness verdict.

## Separate operation and diagnostic follow-ups

These probes use `csbone 0.6.0-dev.5a`. Save each block separately under `out/` and run `./out/csbone check out/NAME.bone C`. No engine changes are needed to run the examples.

**Curved apertures.** A circular through cut works on the guitar panel. Applying the same operation to a curved skin returns exit 2, `E_DOCUMENT` at line 6, “expected a local operation”. This is a missing composition, not evidence that all curved openings are impossible. The car arches use the boundary instead.

```text
model Probe
paint clay = 0.3,0.3,0.3
row a = 0mm,0mm,0mm; 50mm,10mm,0mm; 100mm,0mm,0mm
row b = copy a; 1,1,1; 0mm,0mm,100mm
section cutout = circle 10mm
part door clay = skin open,2,a,b; through cutout,50mm,50mm
```

**Concave edge treatment.** This 3 mm panel supports a 0.5 mm top fillet along both sides of the waist. The corners stay mitered in plan; the quarter round is measured across each edge, not around the plan-view corner. A size that collapses or intersects the offset is rejected, not reduced. The guitar still uses separate binding and rounds only the soundhole mouth.

```text
model Probe
paint clay = 0.3,0.3,0.3
section waist = 0mm:0mm,60mm:0mm,45mm:30mm,60mm:60mm,0mm:60mm
part top clay = panel waist,3mm; edge top fillet 0.5mm
```

**Orientation diagnostics.** A consistently inward closed skin can hide attached trim. Run `quality` and `export` on the following and then swap `a,b` to `b,a`. Both produce 16 triangles, zero boundary edges, zero winding mismatches and no part guidance. Summing `dot(p0,cross(p1,p2))/6` in mm over the indexed faces gives −2000 then +2000 mm³. Local consistency is not an outwardness check. Reversing station order fixed the vehicles. Account for reflected node transforms before interpreting world-space signs.

```text
model Probe
paint clay = 0.3,0.3,0.3
row a = 0mm,0mm,0mm; 0mm,0mm,10mm; 0mm,10mm,10mm; 0mm,10mm,0mm
row b = copy a; 1,1,1; 20mm,0mm,0mm
part body clay = skin closed,0,a,b
```

**Placement, not an engine fault.** A member is placed by its start. The ring below reopens at Y=0…4, not −2…2. Add `| at 0mm,-2mm,0mm` to the member to centre it. The same correction removed 64 mm and 111 mm of lateral tyre offset in the motorcycle and car respectively.

```text
model Probe
paint clay = 0.3,0.3,0.3
section hoop = 10mm:-2mm,12mm:-2mm,12mm:2mm,10mm:2mm
component wheel = frame
member rim clay = revolve hoop
part axle clay = wheel
```
