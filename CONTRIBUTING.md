# Contributing to Bone

Thanks for helping improve Bone. Keep changes small and scoped: one fix or one example edit per change.

## Ground rules

- Edit only source inputs: `src/` for the CLI and `examples/` for `.bone` documents.
- Never commit generated files. Exports go to `out/` (already ignored), and binaries, GLB/PNG/media files, logs, and archives do not belong in Git. Avoid large files entirely.
- Do not overwrite an exported file to test a change — `export` refuses existing targets by design. Pick a new output name instead.

## Build and verify

From the project root, with Blood **0.0.22** and Clang installed and `blood` on your path (SDK next to `std-store`):

```sh
mkdir -p out
blood load .
blood check
blood lint
blood build --release -o out/csbone
./out/csbone --version
./out/csbone check examples/lamp.bone A
./out/csbone check examples/lamp.bone C
./out/csbone export examples/lamp.bone C out/contrib-lamp.glb
```

Open the exported GLB and confirm it looks and measures as expected before sending a change. If a check fails, include the exact command, its exit code, and the JSON error from stderr in your report.

## Try an example edit

Copy an example into `out/`, edit the copy, and export it to a new file — for instance, in a copy of `examples/lamp.bone` change `param rise = 228mm` to `param rise = 300mm` and check that the hinge rises 72 mm while the base stays put. This is the fastest way to confirm a change to dimensions or relationships behaves as intended.

## Reporting bugs

Please include: the `csbone` version (`./out/csbone --version`), your OS, the exact command you ran, a minimal `.bone` file that reproduces the problem, and the stdout/stderr you saw. Remove secrets and private paths from anything you attach, and never post credentials or private data in a public issue — see `SECURITY.md` for the reporting policy.

Keep reproducible outputs in `out/`. Do not commit generated assets, archives or binaries, regardless of size. Explain any required source file larger than 1 MiB.
