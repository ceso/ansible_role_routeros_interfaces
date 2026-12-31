<!-- roles/ansible_role_routeros_interfaces/README.md -->

# ansible_role_routeros_interfaces

[![Molecule](https://github.com/ceso/ansible_role_routeros_interfaces/actions/workflows/molecule.yml/badge.svg)](https://github.com/ceso/ansible_role_routeros_interfaces/actions/workflows/molecule.yml)

Configures the Ethernet ports, PoE output and internet connection (PPPoE or DHCP) of a MikroTik RouterOS device.

# Requirements

- RouterOS 7.24 or later
- The collections in `requirements.yml` and the Python packages in `requirements.txt`

# Role variables

The lists take RouterOS entries, with the option names of RouterOS.

## Ports

| Name | Description | Default |
|------|-------------|---------|
| `routeros_interfaces_management_ports` | Ports the role must leave alone, required | `[]` |
| `routeros_interfaces_ethernet_ports` | `/interface ethernet`, with `default-name` and `name` | `[]` |
| `routeros_interfaces_ethernet_poe_ports` | `/interface ethernet poe`, for devices with PoE output | `[]` |

## Internet connection

The interface list `WAN` holds the interface of the connection, and is empty with `none`.

| Name | Description | Default |
|------|-------------|---------|
| `routeros_interfaces_wan_connection_type` | `pppoe`, `dhcp` or `none`; `none` removes the internet connection from the device | `"none"` |
| `routeros_interfaces_wan_port` | Port of the internet connection, not needed with `none` | `""` |
| `routeros_interfaces_wan_add_default_route` | Add the default route | `true` |
| `routeros_interfaces_wan_use_peer_dns` | Use the DNS servers of the provider | `false` |
| `routeros_interfaces_wan_use_peer_ntp` | Use the NTP servers of the provider, `dhcp` only | `false` |
| `routeros_interfaces_wan_pppoe_allow` | Login methods the provider may use, comma-separated: `pap`, `chap`, `mschap1`, `mschap2`; the login fails when the provider uses none of them | `"chap"` |
| `routeros_interfaces_wan_pppoe_max_mtu` | Bytes | `1492` |
| `routeros_interfaces_wan_pppoe_max_mru` | Bytes | `1492` |
| `routeros_interfaces_wan_pppoe_username` | Required for `pppoe` | `""` |
| `routeros_interfaces_wan_pppoe_password` | Required for `pppoe` | `""` |

# Dependencies

None.

# Example Playbook

```yaml
- name: Configure RouterOS interfaces
  hosts: routers
  connection: local
  gather_facts: false
  module_defaults:
    group/community.routeros.api:
      hostname: "{{ ansible_host }}"
      username: "{{ api_username }}"
      password: "{{ api_password }}"
      tls: true
  roles:
    - role: ansible_role_routeros_interfaces
      routeros_interfaces_management_ports: ["ether7", "ether8"]
      routeros_interfaces_ethernet_ports:
        - default-name: "ether1"
          name: "ether1"
          comment: "Internet"
        - default-name: "ether2"
          name: "ether2"
          disabled: true
      routeros_interfaces_wan_connection_type: "pppoe"
      routeros_interfaces_wan_port: "ether1"
      routeros_interfaces_wan_pppoe_username: "{{ wan_username }}"
      routeros_interfaces_wan_pppoe_password: "{{ wan_password }}"
```

# Tags

`interfaces`, `ethernet`, `wan`.

# License

MIT

<!-- eof -->
