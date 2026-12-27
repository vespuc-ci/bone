# Security policy for Corpus Bone

## Reporting a vulnerability

Email <security@vespuc.ci> with **Bone** in the subject line. Do not post vulnerability details or sample files in public issues, comments, or pull requests. Remove credentials, tokens, personal data, and private paths before sending a report.

## Scope

This policy covers the `csbone` CLI and its handling of `.bone` documents in this repository, including local material references. `csbone` reads a local document (64 KiB limit), validates it, and writes a GLB to a new path you choose; it makes no network connections and never overwrites an existing output file. Validation is not a sandbox: `check` audits specific geometry properties and does not search for every possible defect, so treat untrusted documents with the same care as any untrusted input file.

Material paths, including resolved symlink targets, must stay inside the model directory. Use a dedicated project directory with no sensitive files. Never accept a cache or executable from an untrusted project. Only pass `--csfiber` with an absolute path to a trusted local executable; it runs with your permissions. Provide your own private `--cache` directory outside the project. Neither option comes from the document. Finished packages and built-in paints need no subprocess.

## What to include

Please include the `csbone` version, your OS, the exact command and exit code, a minimal `.bone` reproducer, the stderr JSON, and the impact you observed. Do not include credentials, tokens, private paths, or unrelated personal data.

No response-time or supported-version commitment is published yet; fixes land in the current source line described above.
