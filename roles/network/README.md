# network

systemd-networkd and systemd-resolved in place of ifupdown on Debian 13.

- One `.network` file per interface: DHCP or static
- DHCP uses the MAC as client ID, so the lease survives an OS reinstall
- Boot waits for any interface, not all, so unplugged ports do not stall it
- resolved without LLMNR or mDNS
- Removes `ifupdown`, `isc-dhcp-client` and `/etc/network/interfaces`
- Reboots once at the end of the role when anything changed, instead of restarting the network under the Ansible connection

## Variables

`network_interfaces` (default `[]`): list of interfaces.

| Key | Required | Description |
|---|---|---|
| `name` | yes | Interface name |
| `dhcp` | no | `true` for DHCPv4; the keys below are then ignored |
| `address` | static | Address with prefix, e.g. `192.0.2.10/24` |
| `gateway` | static | Default gateway |
| `dns` | no | List of DNS servers |
| `domains` | no | List of search domains |

```yaml
network_interfaces:
  - name: eth0
    dhcp: true
  - name: eth1
    address: 192.0.2.10/24
    gateway: 192.0.2.1
    dns: [192.0.2.1]
    domains: [example.net]
```

## Notes

- Check mode does not reboot or install systemd-resolved
- After systemd-resolved is installed and before the reboot, name resolution is unavailable; it runs last for that reason
