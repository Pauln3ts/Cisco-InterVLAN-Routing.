# Cisco Inter-VLAN Routing – Configuration Commands

This folder contains the command reference for the Cisco Packet Tracer Router-on-a-Stick project.

## Files

- `01-Switch-S1.txt` — switch hostname, basic security, VLANs, access ports, and trunk.
- `02-Router-R1.txt` — router hostname, basic security, and Router-on-a-Stick subinterfaces.
- `03-PC-IP-Addressing.md` — IP settings entered through each PC's Desktop > IP Configuration.
- `04-Verification-Commands.txt` — commands used to verify the configuration.

## Important notes

- These are consolidated configuration sequences based on the project configuration. They are intended as a readable reference, not a command-history export.
- The passwords shown are lab examples. Do not reuse them for real devices or personal accounts.
- The VTY lines are configured to accept SSH only, but SSH key generation and management IP configuration are not included. Therefore, SSH remote access is not yet fully set up.
- The switch trunk is configured on `GigabitEthernet0/1`; the router connects through `GigabitEthernet0/0`.
