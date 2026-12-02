# openbao

OpenBao server on Debian 13 riscv64, single node.

- Installs the upstream riscv64 `.deb` from [OpenBao releases](https://github.com/openbao/openbao/releases), pinned by version and SHA-256
- Integrated storage (raft), single node, in `/opt/openbao/data`
- One HTTPS listener; by default the self-signed certificate the package generates
- Initialisation and unsealing are manual (Shamir); unseal shares never pass through Ansible

## Variables

| Variable | Default | Description |
|---|---|---|
| `openbao_listen_address` | `127.0.0.1` | Listener address |
| `openbao_port` | `8200` | Listener port |
| `openbao_api_addr` | `https://<listen address>:<port>` | Address advertised to clients |
| `openbao_cluster_addr` | `https://<listen address>:<port + 1>` | Raft cluster address; unused by other nodes while single node |
| `openbao_tls_cert_file` | `/opt/openbao/tls/tls.crt` | Server certificate |
| `openbao_tls_key_file` | `/opt/openbao/tls/tls.key` | Server key |
| `openbao_package` | see `defaults/main/packages.json` | `name`, `version`, `url`, `checksum` (`sha256:<digest>`) of the `.deb` |

## Operation

- A configuration change restarts the service, which seals it; unseal afterwards
- A reboot also leaves it sealed
- First start: `bao operator init`, then `bao operator unseal` with the threshold of shares

## Backup

- Online, while unsealed: `bao operator raft snapshot save <file>`; needs a token with `read` on `sys/storage/raft/snapshot`
- Restore: `bao operator raft snapshot restore <file>`; needs `update` on `sys/storage/raft/snapshot` and unseal shares matching the snapshot
- Snapshots are encrypted by the barrier; store unseal shares separately from them

## Upgrading

- Take the version, URL and digest from the release's `checksums.txt`
- Before pinning, verify the `.deb` against its sigstore bundle: `cosign verify-blob --bundle <file>.sigstore.json --certificate-identity-regexp '^https://github.com/openbao/openbao/' --certificate-oidc-issuer https://token.actions.githubusercontent.com <file>`
