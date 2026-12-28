# Soft surfaces: three static asset trials

These are recipe-specific evaluations for [#42](https://github.com/vespuc-ci/bone/issues/42), not family coverage or human visual approval. No new operations. Use a fresh output directory for each run:

```sh
set -eu
b=./out/csbone
for trial in 'sneaker ball 62mm' 'backpack load 55mm' 'plant droop 62mm'; do
  set -- $trial
  src=examples/$1.bone
  dir=$(mktemp -d "out/$1.XXXXXX")
  rev=$("$b" inspect "$src" C | jq -er .revision)
  "$b" edit "$src" C "$rev" "control:$2" "$3" "$dir/edit.bone"
  for state in base edit; do
    file=$src
    if [ "$state" = edit ]; then file=$dir/edit.bone; fi
    "$b" check "$file" A
    "$b" check "$file" C
    "$b" quality "$file" C > "$dir/$state.quality.json"
    "$b" bindings "$file" C > "$dir/$state.bindings.json"
    "$b" export "$file" C "$dir/$state.glb"
  done
done
```

## Reopened results

Style C, full mesh. Counts are unchanged by each edit. The last column is **unchecked** automatic contact candidates, not a pass rate.

| Recipe | Edit (mm) | Meshes | Triangles | GLB bytes, base → edit | Unchecked / candidates |
|---|---|---:|---:|---:|---|
| [Causeway](examples/sneaker.bone) | ball 54 → 62 | 31 | 109,958 | 5,172,744 → 5,172,628 | 130/132 both |
| [Switchback](examples/backpack.bone) | load 28 → 55 | 28 | 82,082 | 3,416,788 → 3,416,792 | 37/60 both |
| [Lanceleaf](examples/plant.bone) | droop 24 → 62 | 30 | 163,622 | 6,339,020 → 6,339,008 | 65/66 → 73/74 |

Re-exporting each state produced identical bytes. Each public control also exported at both bounds independently from the original C revision. Each primary edit rejected `9999999mm` with `E_RANGE`, a correction and no file. This does not cover every combination.

Decoded the indexed GLBs away from the recipes, composed node matrices and converted metres to mm. Part sets and triangle counts matched `check`. No external buffers or images. All eight PBR assignments per model matched the paint names in `bindings`; material records stayed fixed within each pair. The final assets use constant factors, not fabric or botanical maps. Blender 4.3 imported all six files; checked mesh names, triangle counts, material presence and world bounds within 0.001 mm. Compared neutral and shaded Cycles views with a common camera, scale and lighting per pair.

`quality` reported zero boundary, non-manifold and winding errors, duplicate or collapsed triangles and shading disagreements. First and last column positions matched on every sampled row of `upper`, `sack` and `fanA`. This checks positional closure, not tangent continuity across parts. For joins, tested triangle overlaps in Blender BVHs: contact here allows insertion, not necessarily a flush fit. Strip measurements use unsigned nearest-triangle distances at underside stations; a nearby fold could be the nearest face.

### 28 · Sneaker

- Sole width 107.02 → 122.81 mm; upper 96.86 → 111.14 mm. The forwardmost sole vertex lies 6.43 mm off the Z centreline. Counter, collar and heel loop stayed fixed. A downward ray at X = −85, Z = 0 first hits the upper at Y = 41 mm in both states: the heel cup is recessed, not painted on.
- Outsole/foam, foam/upper and heel loop/upper intersect. Collar, toe guard, both stays, outer wing and piping: 926 centres per state within 0.001 mm. Narrowing the collar trim from 10 to 3 mm reduced maximum base edge distance from 4.682 to 1.228 mm. The toe guard still reaches 1.607 mm.
- Neutral: the top view shows the wider forefoot and unchanged opening. Shaded: the first laces disappeared into the vamp. Raising the cubic handles restored three visible crosses. On `crossE`, the most negative signed nearest-face distance among base triangle centroids improved from −9.40 to −1.51 mm (upper triangle normal for sign). Ends still enter the upper. Eyelets sit on it, not through punched holes. The last crossing rides high. Not a threaded or tensioned lace simulation.

### 27 · Backpack

- Maximum shell motion 33.864 mm. Pocket translates +27 mm in Z (worst component residual <0.001 mm); straps, adjusters and handle stay fixed. Separately setting `crease` to zero moves the shell up to 8.650 mm. Both straps, both adjusters, handle and pocket intersect the sack. The zipper bridge meets both side runs.
- Lower band, two seams, two zip runs, two harness strips and pocket mouth: 1,000 centres per state within 0.001 mm. Narrowing and raising the band reduced worst edge distance from 2.647 to 0.916 mm across the pair.
- Neutral: the diagonal dent and asymmetric pocket fold survive loading; the back view separates both padded loops. Shaded: the slider and pull stand out. The initial dyed weave looked oversized and changed scale between pocket and shell. Plain PBR avoids that pattern but looks smooth, not woven. The zippers are applied details on closed volumes, not working openings.

### 39 · Plant

- Nine petioles intersect their respective blades. Pot, soil, band and stems stay fixed; blades move up to 38.166 mm, total height 567.74 → 556.60 mm. At row 24 of `fanA`, distances from column 32 to the two margins (0 and 64) differ by 2.43 → 2.35 mm. Setting `curl` alone to 0° moves that blade up to 6.231 mm.
- Nine midribs: 657 centres per state within 0.001 mm; maximum edge distance 0.232 mm. Neutral: droop is clearest on the outer leaves. Shaded: young and mature greens separate, but the repeated blade outline and uniform soil are visible. This is basal growth, not recursive woody branching or a test of leaf translucency.

## Shared operation limits to track separately

Save as `out/strip.bone`. Both strips deliberately sample the same path; inspect them separately, not as overlapping visible layers.

```text
model Saddle
paint grey = 0.3,0.3,0.3
row a = -40mm,0mm,0mm; 0mm,20mm,0mm; 40mm,0mm,0mm
row b = copy a; 1,1,1; 0mm,0mm,80mm
part crown grey = skin open,4,a,b
part broad grey = tape crown,0.5,0.1,0.5,0.9,30mm,2mm,32
part fine grey = tape crown,0.5,0.1,0.5,0.9,3mm,2mm,32
```

1. **Transverse fit.** `./out/csbone export out/strip.bone C out/strip.glb`. In each strip's POSITION stream, sample vertices `9i + {0,1,2}` (edge, centre, edge) for `i = 0…32` against `crown` triangles in world mm. Both centre lines are within 0.001 mm, yet the maximum edge distances are 2.376 and 0.047 mm. More longitudinal samples cannot curve a straight transverse section. Narrow tape is a workaround; consider conforming across width only where required.
2. **Physical repeat.** `./out/csbone bindings out/strip.bone C` reports unknown scale for all 1,024 crown triangles and approximate 32 mm/UV for each strip. The backpack's `sack` alone has 77,760 unknown-scale indices. Unknown is not a missing UV or proof of distortion. A physical weave needs a measured skin metric before repeat can be relied on.

Neither limitation establishes a need for a shoe, bag or plant operation. The lace routing and material choices above are recipe findings. No collision-free, photorealistic or human acceptance claim.
