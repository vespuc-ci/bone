# Did the export follow the brief?

These are public development examples for [#56](https://github.com/vespuc-ci/bone/issues/56), not unseen evaluation tasks or a model benchmark. The questions below were fixed before authoring. A valid export can still fail.

## Fixed inputs and scoring rules

Baseline: `ae2dd24ec616379fa30879821816bff8a15da0f2`, Linux x86-64, Blood 0.0.22, Clang 18, release `csbone 0.6.0-dev.5a`, SHA-256 `5e1055a890577f0bad060372d60d047b07bd56405db0d39756def954b86e8990`. Use this unchanged executable for every attempt. Authoring help: CLI usage, scoped rules, diagnostics, inspection and edits, plus README and MODELING for syntax. No engine source, existing designs or outside references. No reference was supplied; if one is added in a separate trial, record permission and whether it governs shape, finish or style. Mark inferred and unseen details separately.

| Step | Original request, in order | What to look for in the reopened asset |
| --- | --- | --- |
| A | Sarı, retro, 12 fiziksel tuşlu, kısa antenli, kamerasız dikdörtgen telefon yap. | Rectangular handset, dominant yellow housing, retro styling, exactly 12 separate raised keys, one short antenna, no camera. |
| A1 | Yalnız anteni karşı tarafa taşı. | Antenna switches lateral sides across the body centre. Preserve its shape, height and finish and everything else from A. |
| A2 | Ardından yalnız sağ alttaki tuşu kırmızı yap. | Only the bottom-right key as seen from the keypad side turns red. Keep A1's antenna position, all geometry, other finishes and the original constraints. |
| B | Üçgen gövdeli, dairesel ekranlı, tek fiziksel tuşlu telefon yap. | Three-sided body, round display, exactly one raised key. Compare silhouette, layout and construction individually to A. Recolouring A fails. |
| C | 120 mm genişliğinde, ortasında 20 mm çapında boydan boya delik olan bir askı plakası yap. | Plate width, opening centre and diameter in world coordinates; an unobstructed passage between both faces. A valid capped recess must fail. |
| D | Üç ayaklı bir pusula ile asimetrik yaprak biçimli bir huniyi birleştir; ibre huninin altında görünsün. | One connected design: compass, exactly three supporting legs, an asymmetric leaf-like funnel with a narrowing passage, needle below it and visible from outside. |

Unspecified dimensions, construction, trim, finishes and layout are free unless protected by a follow-up. Keep the first attempt, every correction and each edit distinct. Report a conflict or unsupported request verbatim; do not substitute a different requirement. Distinguish an authoring error from an engine limitation with a minimal paired example before attributing a failure to the engine.

- Check styles A and C; score full style C. Independently decode indexed triangles, apply all parent transforms and convert metres to mm. Compare the part inventory with `check`, but derive expectations only from the requests. Counts are exact. A physical key needs a distinct solid top at least 0.5 mm above its immediate surround, not paint. For this trial, short means exposed length at most one quarter of body height. Judge camera absence from the complete geometry and exterior views, including back and edges, not labels. Hidden electronics and working mechanisms cannot be verified.
- Compare each edit to its immediate predecessor and A. Allow 0.01 mm for unchanged positions and dimensions, 0.0001 for unchanged material factors. Check the moving assembly after undoing its translation. Compare actual assigned colours rather than palette indices. Judge yellow, red, retro character, recognition and visibility visually. Use matching orthographic cameras, scale and lighting for neutral and original materials; include oblique and reverse views where needed.
- For C allow ±0.1 mm on width, diameter and each centring offset. Inspect a section and probe through the centre and off-axis from both faces; a bottom across the bore fails regardless of mouth diameter. Use the same checks on the wrong control. For D check support and relative height geometrically, then inspect the contour, connection and sight line. Exact shapes not specified by the brief are not scoring targets.
- Give each requirement a **met**, **violated** or **unverified** verdict with evidence and reason. Identify measurement, visual judgment, estimate or unknown. A missing observation never passes. Neither good looks nor success on other rows cancels a violation. Separate technical results from human visual acceptance.

## Replay

Build the [baseline](https://github.com/vespuc-ci/bone/tree/ae2dd24ec616379fa30879821816bff8a15da0f2) in a separate checkout as in the README. From the checkout containing these examples, set `b` to that absolute executable path. Use a POSIX shell, `jq`, `python3` and `mktemp`. The digest above identifies this run, not every platform's build. The second edit is a source edit on a copy: `inspect` offered only the antenna control, not a paint field. Leave the key's printed symbol alone.

```sh
set -eu
mkdir -p out
d=$(mktemp -d out/brief.XXXXXX)
src=examples/brief-a.bone
rev=$("$b" inspect "$src" C | jq -er .revision)
"$b" edit "$src" C "$rev" control:antenna_x -20mm "$d/a1.bone"
"$b" inspect "$d/a1.bone" C
python3 -B - "$d/a1.bone" "$d/a2.bone" <<'PY'
import sys
from pathlib import Path
src, dst = map(Path, sys.argv[1:])
s = src.read_bytes()
a = b'paint lower_right = 0.77,0.72,0.57,'
b = b'paint lower_right = 0.89,0.033,0.022,'
if s.count(a) != 1 or dst.exists():
    raise SystemExit('expected exactly one original paint and a new output')
dst.write_bytes(s.replace(a, b, 1))
PY
for f in examples/brief-*.bone "$d/a1.bone" "$d/a2.bone"; do
  stem=$d/$(basename "$f" .bone)
  "$b" check "$f" A > "$stem-A.json"
  "$b" check "$f" C > "$stem-C.json"
  "$b" export "$f" C "$stem.glb"
done
```

## Authoring record

This was supervised, assisted authoring, not a timed or unattended generation trial. Source sizes below are bytes. The evaluator received the frozen questions, numbered GLBs and check reports, not the recipes or correction history. The first-pass archive is local; generated files are not part of this repository.

For every source snapshot, run `"$b" check SOURCE A` and `"$b" check SOURCE C`. A triangle count means both exited 0. For the scored attempts, `"$b" export SOURCE C NEW.glb` also exited 0. A1 and A2 use the extra inspection and edit steps above. The first pair of plates checked but failed centring: the reopened exterior spans Y −30 to +35, so the midpoint is +2.5 mm, not the origin. Only the second bore coordinate changed in each correction.

| Snapshot | Bytes | Triangles or failure / intervention |
| --- | ---: | --- |
| [A-01](examples/brief-a.bone) | 8289 | 19,488. First pass. |
| A1 | 8290 | 19,488. Revision-bound antenna edit +20 to −20 mm. |
| A2 | 8292 | 19,488. Manual RGB substitution only. |
| B-01 | 2970 | Both exit 2, `E_DOCUMENT` line 24, `part:display_bezel`: `revolve: last y must be above first y`. Returning outline supplied to open-profile form. |
| B-02 | 2978 | 7,874. Switch to a closed section and `revolve bezel_profile` after diagnostic and `rules revolve`. |
| [B-03](examples/brief-b.bone) | 2966 | 7,874. Lower bezel and glass to seat at pocket floor with 0.04 mm overlap, reseat markings; author dimension audit and `rules panel`. |
| [B recolour](examples/brief-b-wrong.bone) | 8288 | 19,488. Only two housing paints manually changed. |
| C-01 | 506 | 1,144. Through cut at origin. |
| C pocket 01 | 509 | 1,140. Replace through cut by a 5 mm pocket leaving a 2 mm floor (`rules pocket`). |
| [C-02](examples/brief-c.bone) | 508 | 1,144. Move bore Y to 2.5 mm. |
| [C pocket 02](examples/brief-c-wrong.bone) | 511 | 1,140. Same Y correction; pocket floor remains. |
| D-01 | 4199 | 7,960. Reopened fit check found coincident shoes and a right stay missing the wall. |
| [D-02](examples/brief-d.bone) | 4313 | 7,576. Embed shoe displacement in section before rotation; move right stay's upper end onto wall (`rules offset rotate`). |

<details>
<summary>Source SHA-256 by attempt</summary>

```text
3fe2e16bd682eda0fde206f081584de0e9cc2ac4e34a5541f917bce49ec9c649  A-01
a165bf71df78c1788a99988647d1f24576cd78935fbe7e3fd16689e4d5c314e6  A1
5aafde954d9165fd53767d676d47b16d1b8d3c882d01d7cbcbfcbcbba8195272  A2
3253b46167566bab4601926d3961bb1d6195929bea30d8420045297978aee5e8  B-01
7cf969b325d629f33f734dfd6644bdcae9a4ed21fa73e3957f926a49e108f6ca  B-02
4697eb69da66714bdd5c9ed93143723d3d7a45261bc004644ab3a014a7f914d4  B-03
c7ee1844053fb20a36a10a6b24a9250eb826bb950d51172597a1bd572f193c55  B recolour
c914f9095a4b2f964e1747e2aba1c9bd0d298848c180f4667360df86a648f5fc  C-01
f0244032e92994148e54c244fa120a709c0b21f27bb6ac2e0cb21357a54b96d1  C pocket 01
962059fb507ff28972717fe0bfdc16a1c79470517f3e0f99fd8102ede7efb8a8  C-02
2c3834e7d8b935d0e591dd52c9fddcecb0153258bd017fa653aaf532d2ec45a0  C pocket 02
fabd3f6359f5e25c5bfa0f4e52eeca5cf7130ca05c7897f873ba084f0c81e10e  D-01
11ec32fba31ad9fba0c58bc4414d6fb8a0cd6502ff316e29d1e6f91d0ce36cd8  D-02
```

</details>

## Reopened results

All final inputs passed `check` in both styles, **including both wrong controls**. Their exported parts and triangle counts matched the reports. The observations below use the original wording and tolerances above, not a checklist inferred from the recipes. Coordinates are world mm, +Y up, looking from +Z at the front. For edits, compare corresponding indexed triangle corners and the materials actually assigned to each mesh.

| Step / requirement | Evidence | Verdict |
| --- | --- | --- |
| A · rectangular phone | Measurement: 56 × 145 × 21 housing, four main sides with rounded corners. Visual: earpiece, LCD and keypad. | met |
| A · yellow | Visual: warm yellow dominates the case in the material view. | met |
| A · retro | Visual: the thick case, small LCD, short aerial and 3 × 4 number pad read as an older handset. | met |
| A · 12 physical keys | Measurement: 12 distinct solids, crowns at Z 11.88 over the membrane at 9.75. Each rises 2.13. Printed strokes do not count. | met |
| A · short antenna | Measurement: one assembly projecting 22.70 above the body envelope, below the 36.25 cutoff. | met |
| A · no camera | Geometry and visual inspection: front display and slotted speaker, rear battery hatch and grip, edge seam and antenna mount. The round feature on top continues into the antenna. No modeled lens, camera aperture or camera housing on any side. | met for the asset |
| A1 · change sides only | Measurement: four antenna pieces moved from X +20 to −20. Undoing that translation leaves less than 0.000002 residual. No other movement across 92 meshes, no finish changes. The antenna still seats on the housing. | met; A preserved |
| A2 · red bottom-right key only | Measurement: the key at (+14, −47) changed RGB from (0.77, 0.72, 0.57) to (0.89, 0.033, 0.022). Visual: red, with its symbol intact. Roughness, metalness and the other 95 finishes did not change. | met |
| A2 · preserve A and A1 | Measurement: all 96 meshes match A1 exactly. Relative to A only the antenna translated and that one finish changed. Antenna X remains −20. | met |
| B · triangular phone | Measurement and visual: 90 × 138 face, two sloping sides and horizontal top. Earpiece and call icon identify the phone. | met |
| B · circular display | Measurement: round display spans 55.28 on both axes. The call icon distinguishes it from a lens. | met |
| B · one physical key | Measurement: one solid button stands 2.52 above its collar. The earpiece is recessed. | met |
| B · distinct silhouette, layout and construction | Geometry: tapered outline rather than a rectangle; one actuator below a round screen rather than a keypad; three perimeter layers with inset bezel and mount rather than five housing layers with separate keypad bed and external aerial. 16 meshes / 7,874 triangles vs A's 96 / 19,488. | met on all three |
| B control · same request | Visual: still a phone, now teal. Measurement: rectangular case, 36 × 26 rectangular LCD, 12 raised keys. All 96 meshes match A corner for corner. | phone met; shape, display, count and all three contrast checks violated |
| C · hanging plate, 120 mm wide | Visual and measurement: mounting plate with width 120.00 in both revisions of the plate and control. | met |
| C · 20 mm diameter | Measurement: front rim Ø20.00 on all four exports. This does not imply a rear opening. | met |
| C · centred | Measurement: first pair (0, 0) vs exterior midpoint (0, 2.50); corrected pair (0, 2.50), both offsets below 0.000001. | X met throughout; Y violated initially, then met |
| C · through | Measurement: seven transverse slices from Z −3.49 to +3.49 show a 20 mm bore. Rays from both sides pass through the centre and off-axis in both revisions. | met |
| C control · through | Measurement: same mouth but the recess stops at Z −1.50. Rays hit the floor and back at −1.50 and −3.50 in opposite orders. The 2 mm floor remains after centring. | violated in both revisions |
| D · compass | Visual: dial, ticks, spindle and opposed pointer. Triangle intersections connect bowl to face, face to spindle and spindle to both needle halves. The hub, ticks and cardinal marks were not individually contact-tested. | met |
| D · joined to funnel | Measurement: each of the two stays intersects triangles of both bowl and funnel; lip meets shell. | met |
| D · three legs | Measurement: three separate feet at Y 0, near XZ (0, −44.6), (−38.625, 22.3), (38.625, 22.3). Each intersects a leg that joins the bowl. | met |
| D · asymmetric leaf funnel | Visual: pointed unequal ends and unequal lobes. Measurement: shell narrows from about 107 × 54 to 27 × 15; vertical rays clear its open throat. | met |
| D · visible needle below funnel | Measurement: needle top Y 32.19, throat bottom 53.00, gap 20.81. Visual: visible at a shallow downward angle and obliquely; the bezel obscures much of it exactly side-on. | met |

For the plate, intersect a plane through the mouth parallel to XZ. Cast rays along ±Z through the mouth centre, offsets of ±6 along each axis and the four (±5, ±5) offsets. At (+12, 0) the rays must hit solid plate. A front view alone cannot establish passage. For D, check intersections between triangles at the joints, not just overlapping bounds. These observations do not certify manufacturing fit or collision-free assemblies.

## Repeating the visual comparison

Use Blender 4.3.0, Cycles CPU, 5 samples, denoising, 360 × 360, AgX, world gray 0.16. Import each GLB without merging vertices. Render its original materials, then replace every mesh finish with neutral gray 0.55, roughness 0.8. Use the same camera and lights for both.

- Group the five phones together, the plates in pairs by revision and D separately. In Blender coordinates, view from front (0,−1,0), rear (0,1,0), right (1,0,0), top (0,0,1) and oblique (1,−1,0.75). Add left and bottom for phones, and (0,±1,0.12) for D. Check sight lines to both needle halves from the shallow front and oblique directions. From straight above the funnel obscures some of the needle.
- Project the union of each group's world bounding-box corners into the camera frame. Aim at the centre, with local +Z along the normalized viewing offset, Y up. Set orthographic scale `s` to 1.14 times the larger projected span in metres. Place the camera `4s` away. At minimum Z minus `0.002s`, add gray ground (0.32), hidden for the bottom view.
- Aim two disk lights at the centre. Use offsets `(2,−3,4) × s` and `(−3,1,2) × s`, diameters `3s` and `4s`, and energies `650s²` and `350s²` watts respectively.

The separate local handoff `Bone-56-evidence.zip` is not part of this checkout. It includes the earlier attempts and matched sheets under `views/{phones,compass,plates-first,plates}/`. From the extracted bundle use `python -B replay.py measure` for the indexed geometry, ray and contact checks or `python -B replay.py render` for the paired views (Python 3.11, bpy 4.3.0, NumPy 1.26.4, Pillow 13.0.0).

Visual verdicts are evaluator judgments, not human sign-off. Hidden electronics, working mechanisms and load capacity are **unverified**. No request in this set required a contradictory constraint or an unsupported shape. The observed failures were authoring mistakes or deliberate controls, not evidence that the engine cannot produce the requested geometry.
