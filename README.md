# mindstone

Ansible configuration for `risky`, a StarFive VisionFive 2 (riscv64) running Debian 13 from NVMe.

- end0: DHCP, recovery port
- end1: static `10.88.0.9/24`, the regular address
- Only one port is cabled at a time
- A port works only if it is cabled at boot: the stmmac driver cannot open a port without PHY link and networkd does not retry. After moving the cable, power-cycle the board

## Prerequisites (manual, per OS install)

- User `binarycodes` with passwordless sudo
- SSH public key for `~/.ssh/id_homelab` in `~binarycodes/.ssh/authorized_keys`

## Usage

```sh
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml --check --diff   # preview
ansible-playbook site.yml
```

After an OS install, end1 is not configured yet; reach the host over end0's DHCP address:

```sh
ansible-playbook site.yml -e ansible_host=<end0-dhcp-address>
```

## Development

- `pre-commit install` once per clone; commits then run `ansible-lint` (production profile)

## Roles

- `base`: APT sources (deb822) and security-only unattended upgrades, locale, timezone and time sync, key-only SSH, nftables firewall, periodic TRIM, admin tools
- `network`: systemd-networkd and systemd-resolved replace ifupdown; reboots the host when the configuration changes

## Out of scope

- Bootloader firmware in SPI flash (U-Boot); updated by hand
