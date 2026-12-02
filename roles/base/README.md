# base

Base configuration for a Debian 13 host.

- Hostname, mapped to `127.0.1.1` in `/etc/hosts` with the FQDN first when a domain is set
- APT sources in deb822 format; legacy `sources.list` removed
- Unattended upgrades from stable, `-updates` and `-security`; automatic reboot at a set time when an upgrade needs it
- No recommended or suggested packages
- Unused packages autoremoved; Debian keeps the running and previous kernel
- Locale and timezone, time sync with systemd-timesyncd; services get `TZ=:/etc/localtime`
- Empty login banner: static motd emptied, dynamic motd scripts not executable
- Key-only SSH, no root login; short login grace time, capped unauthenticated connections and sessions
- Kernel hardening sysctls: kernel pointers, dmesg, perf, kexec, SysRq, ptrace, io_uring, ICMP redirects, source routing
- nftables: inbound drop except established, loopback, ICMP, DHCP replies, SSH and listed services from allowed networks; forwarding dropped
- Periodic TRIM (`fstrim.timer`)
- Admin tools; kitty terminfo

## Requirements

- The connecting user has an SSH key in `authorized_keys`; the role fails before disabling password login otherwise
- Collection `community.general`

## Variables

| Variable | Default | Description |
|---|---|---|
| `base_hostname` | inventory hostname | Hostname |
| `base_domain` | `""` | DNS domain for the FQDN; empty for none |
| `base_locale` | `en_US.UTF-8` | System locale (`LANG`) |
| `base_timezone` | `Etc/UTC` | Timezone |
| `base_apt_mirror` | `http://deb.debian.org/debian` | Main and updates mirror |
| `base_apt_security_mirror` | `http://security.debian.org/debian-security` | Security mirror |
| `base_apt_components` | `[main, non-free-firmware]` | APT components |
| `base_upgrade_reboot_time` | `04:00` | Time of the automatic reboot after an upgrade that needs one |
| `base_packages` | `htop`, `kitty-terminfo`, `lm-sensors`, `nvme-cli`, `smartmontools` | Extra packages |
| `base_ssh_allow_ipv4` | `[]` | IPv4 networks allowed to reach SSH |
| `base_ssh_allow_ipv6` | `[]` | IPv6 networks allowed to reach SSH |
| `base_firewall_allow` | `[]` | Further inbound services; see below |

At least one SSH network is required; the role fails otherwise.

`base_firewall_allow` entries:

| Key | Description |
|---|---|
| `name` | Comment in the ruleset |
| `port` | Destination port |
| `proto` | `tcp` or `udp` |
| `ipv4` | IPv4 source networks; optional |
| `ipv6` | IPv6 source networks; optional |
