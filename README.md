# mindstone

Ansible configuration for `risky`, a StarFive VisionFive 2 (riscv64) running Debian 13 from NVMe.

## Prerequisites (manual, per OS install)

- User `binarycodes` with passwordless sudo
- SSH public key for `~/.ssh/id_homelab` in `~binarycodes/.ssh/authorized_keys`

## Usage

```sh
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml --check --diff   # preview
ansible-playbook site.yml
```

## Development

- `pre-commit install` once per clone; commits then run `ansible-lint` (production profile)

## Roles

- `base`: APT sources (deb822) and security-only unattended upgrades, locale, timezone and time sync, key-only SSH, nftables firewall, periodic TRIM, admin tools

## Out of scope

- Bootloader firmware in SPI flash (U-Boot); updated by hand
