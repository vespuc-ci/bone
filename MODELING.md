# Modeling with Bone

Pick an example by what should happen after an edit. Pass the topics to `./out/csbone rules` for syntax and prerequisites. For instance, `./out/csbone rules on` also explains `machine` and `face`. For other topics, see the [accepted names](src/rules.blood).

| Goal | Example | Topics for `rules` |
| --- | --- | --- |
| Raise a hinge and carry the shade with it | [Lamp](examples/lamp.bone) | `anchor at rotate` |
| Widen a grille without widening its slots | [Radio](examples/radio.bone) | `machine cut linear` |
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

## Attach parts

- `at` follows position only. `start` and `end` are section centers, not bounding-box corners. Without placement, a sweep keeps its path coordinates.
- `follow` inherits the parent's axes, including reflections. Rotation is local; `offset` stays in world axes.
- `on` aligns local +Y with a named machine face. A cut that splits or removes the face breaks the attachment. Fix the named region rather than guessing a face by index.

For a closed `skin`, keep end sections visible from their centers so the cap triangles stay inside. Inspect the result after strong deformations: `check` cannot rule out every self-intersection.

## Match materials to a GLB

```sh
./out/csbone bindings examples/armchair.bone C paint:upholstery
```

This selects the seat and back cushions, not the piping or wood. Keep the slot ID, revision and style alongside the export. Rediscover after edits: material indices can change and two paints can share the same image.

`uses[].charts` partitions a primitive by index elements, not bytes or triangles. A chart describes scale, not a new paint. For each known axis, multiply UV by `mm_per_uv / repeat_mm`. `exact` describes planar scale; `approximate` uses projection, so a curved path can be longer. Never assume a physical repeat for `unknown`.
