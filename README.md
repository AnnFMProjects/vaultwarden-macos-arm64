# Vaultwarden for macOS (Apple silicon)

A build recipe, nothing else. GitHub builds the open-source
[Vaultwarden](https://github.com/dani-garcia/vaultwarden) server for Apple
silicon Macs, so a small Mac never has to compile it.

- `VERSION` holds the upstream release tag to build (for example `1.37.5`).
- Changing `VERSION` on `main` runs the workflow: it builds that tag, starts it
  once as a smoke test (`/alive` and `/api/config`), and publishes a release
  `v<version>` with the binary and its SHA-256 checksum.
- There is no vault data, configuration or secret in this repository.

## Using a release

Download the binary and its `.sha256` file, check the checksum, then swap it in
for your current binary with a backup and a health check, keeping the old one to
roll back to.

## Licence

Vaultwarden is AGPL-3.0, (c) its authors. This repository only automates
building the unmodified upstream source; the recipe itself is under the same
licence.
