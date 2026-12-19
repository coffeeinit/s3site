# Notice

Origin: s3site by rhnvrm, github.com/rhnvrm/s3site.

License note: the source zip held no LICENSE file.
The original README states "BSD-2-Clause" in its License section.
The original flake.nix states `license = licenses.bsd2`.
`LICENSE` in this repo holds the standard BSD-2-Clause text.
The copyright holder line uses the module owner name, rhnvrm.
Verify the holder name with the author before a public push.

CoffeeInit changes (2026-12-19):

- Hosted mode only. Discovery mode code is removed:
  bucket scan, archive listing, filename-to-host mapping.
- `-sites-config` is now required.
- Dropped `pkg/s3watcher` (unused by the server), docs site,
  Nix flake, and release workflows.
- Module renamed to `github.com/coffeeinit/s3site`.
- Go 1.27.0 with toolchain go1.27.5. `slices.Sort` in place
  of `sort.Strings`. slog logging stays.
- Integration test skips without `AWS_S3_ENDPOINT`
  and uses declared hosted sites.
- One simple CI workflow.
