# VLAN Lab – EVE-NG

## Objective
Create two VLANs (IT and HR) across two access switches connected to a
multilayer switch (MLS), and test connectivity inside each VLAN.

## Topology
![Topology](topology.png)

- 1 x MLS (multilayer switch)
- 2 x Access switches (SW1, SW2)
- 4 x VPCs

## VLAN Table
| VLAN ID | Name | Subnet          |
|---------|------|-----------------|
| 10      | IT   | 192.168.10.0/24 |
| 20      | HR   | 192.168.20.0/24 |

## Port Assignment
| Device | Port | Connected To | Mode   | VLAN |
|--------|------|--------------|--------|------|
| SW1    | e0/0 | MLS e0/0     | Trunk  | -    |
| SW1    | e0/3 | VPC3         | Access | 10   |
| SW1    | e0/2 | VPC4         | Access | 20   |
| SW2    | e0/1 | MLS e0/1     | Trunk  | -    |
| SW2    | e0/3 | VPC5         | Access | 10   |
| SW2    | e0/2 | VPC6         | Access | 20   |

## Configuration Steps

### 1. SW1 and SW2
- Created VLAN 10 (IT) and VLAN 20 (HR).
- Set the PC ports to access mode and assigned each one to its VLAN.
- Set the uplink to the MLS as a trunk:
  `switchport trunk encapsulation dot1q`
  `switchport mode trunk`

### 2. MLS
- Created VLAN 10 and VLAN 20.
- Configured the links to SW1 and SW2 as dot1q trunks.

### 3. Testing
- Pinged PCs in the same VLAN across both switches.

## Results
- VLAN 10 <-> VLAN 10: ping successful.
- VLAN 20 <-> VLAN 20: ping successful.
- VLAN 10 <-> VLAN 20: not reachable. This is expected, because VLANs
  separate traffic at Layer 2.

## Verification Commands
- `show vlan brief`
- `show interfaces trunk`

## Next Step
- Configure inter-VLAN routing on the MLS (SVIs + `ip routing`) so the
  two VLANs can communicate.

## What I Learned
- How to create VLANs and assign access ports.
- How trunk links carry multiple VLANs between switches.
- VLANs isolate traffic, so a Layer 3 device is needed for communication
  between them.
