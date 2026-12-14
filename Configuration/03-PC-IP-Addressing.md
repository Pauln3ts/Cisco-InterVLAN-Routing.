# PC IP Addressing

Configure each PC in Cisco Packet Tracer:

**PC > Desktop > IP Configuration > Static**

Subnet mask for all six PCs: `255.255.255.0`

| PC | Department | IP address | Default gateway |
|---|---|---|---|
| PC0 | Administration / VLAN 10 | `192.168.10.11` | `192.168.10.1` |
| PC1 | Administration / VLAN 10 | `192.168.10.12` | `192.168.10.1` |
| PC2 | Sales / VLAN 20 | `192.168.20.11` | `192.168.20.1` |
| PC3 | Sales / VLAN 20 | `192.168.20.12` | `192.168.20.1` |
| PC4 | IT Support / VLAN 30 | `192.168.30.11` | `192.168.30.1` |
| PC5 | IT Support / VLAN 30 | `192.168.30.12` | `192.168.30.1` |

These settings are entered through each PC's graphical IP Configuration window;
they are not IOS commands entered on the router or switch.
