# step_ca

Smallstep `step-ca` and `step-cli` on Debian 13 riscv64.

- Installs the riscv64 `.deb`s from [step-ca-riscv](https://github.com/cloudyhomelab/step-ca-riscv) releases; upstream and Debian ship none for riscv64
- Each package is pinned by version and SHA-256
- Installs `opensc` and `pcscd` for a PKCS#11 hardware token

## Variables

`step_ca_packages` (default in `defaults/main/packages.json`): list of packages.

| Key | Description |
|---|---|
| `name` | Package name |
| `version` | Package version, as `dpkg-deb -f <file> Version` reports it |
| `url` | `.deb` download URL |
| `checksum` | `sha256:<digest>` from the release's `SHA256SUMS` |

## Upgrading

- Take the new version, URL and digest from the release; check provenance with `gh attestation verify <file> --repo cloudyhomelab/step-ca-riscv` before pinning
