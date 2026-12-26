# Working on Bone

Agent workflow: follow ~/.agents/workflow/WORKFLOW.md.

## Where to start

- Changing a model? Edit its `.bone` file in `examples/`, not the engine. Use `./out/csbone rules TOPIC` for the relevant syntax.
- Changing the language? Start with `declaration` or `geometry` in `src/document.blood`. Keep the matching topic in `src/rules.blood` accurate.
- Changing an edit? Trace `edited_source` in `src/document.blood`. `src/context.blood` reports dependencies, not extra edit targets. Bind the active definition to the source revision **and** style.
- For export differences, compare the part list from `check` with the reopened GLB before changing `src/glb.blood`. Model lengths normalize to mm; glTF uses metres.

## Verify from the repository root

Use Blood 0.0.22 and Clang. Run `blood load .` on a fresh checkout.

```sh
mkdir -p out
blood check && blood lint && blood build --release -o out/csbone
./out/csbone check examples/lamp.bone A
./out/csbone check examples/lamp.bone C
```

For an edit or geometry change, replay the [lamp edit](README.md). Compare the base and hinge in both exports. Always use new output paths under `out/`; never commit generated assets.
