# Contributing to Bone

[Build the CLI](README.md#build), then check both styles of the model you changed:

```sh
./out/csbone check examples/lamp.bone A
./out/csbone check examples/lamp.bone C
```

For a geometry or editing change, run the [lamp example](README.md#raise-the-lamp) with fresh paths. Reopen both GLBs. Check that the hinge and shade rise together without moving the base. For a different model, state which parts should move and which should stay fixed.

Keep the editable `.bone` input in `examples/`. Generated models, images, archives, logs and binaries belong outside Git. Use `out/` locally. Discuss any source file over 1 MiB before submitting it.

For a bug report, include `./out/csbone --version`, your OS, the smallest failing model, command, exit code and output. Remove private paths and secrets. Follow the [security policy](SECURITY.md) for vulnerabilities.
