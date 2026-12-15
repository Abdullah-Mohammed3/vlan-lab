# VLAN Lab – EVE-NG

## Objective
Create two VLANs (IT and HR) across two access switches connected to a
multilayer switch (MLS), and test connectivity inside each VLAN.

## Topology
![Topology](images/topology.png)

- 1 x Multilayer switch (MLS)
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
| MLS    | e0/0 | SW1 e0/0     | Trunk  | -    |
| MLS    | e0/1 | SW2 e0/1     | Trunk  | -    |

## Configuration Steps

### 1. SW1 and SW2
- Created VLAN 10 (IT) and VLAN 20 (HR).
- Set the PC ports to access mode and assigned each one to its VLAN:
  `switchport mode access`
  `switchport access vlan <id>`
- Set the uplink to the MLS as a trunk:
  `switchport trunk encapsulation dot1q`
  `switchport mode trunk`

### 2. MLS
- Created VLAN 10 and VLAN 20.
- Set the links to SW1 and SW2 as 802.1Q trunks:
  `switchport trunk encapsulation dot1q`
  `switchport mode trunk`
- Created the VLAN interfaces (SVIs) for VLAN 10 and VLAN 20.

### 3. Testing
- Pinged PCs in the same VLAN, including across both switches.
- Pinged PCs in different VLANs to confirm they are isolated.

## Screenshots

### VLANs on SW1
![VLAN brief SW1](images/sw1-vlan-brief.png)

### VLANs on SW2
![VLAN brief SW2](images/sw2-vlan-brief.png)

### Trunk Status
![Trunk status](images/trunk-status.png)

### Connectivity Test
![Ping VLAN 10](images/ping-vlan10.png)
![Ping VLAN 20](images/ping-vlan20.png)

## Results
- VLAN 10 <-> VLAN 10: ping successful (across both switches).
- VLAN 20 <-> VLAN 20: ping successful (across both switches).
- VLAN 10 <-> VLAN 20: not reachable. This is expected at this stage,
  because inter-VLAN routing is not enabled yet.

## Device Configs
Full running configs are in the [`configs`](configs/) folder:
- [MLS](configs/MLS.txt)
- [SW1](configs/SW1.txt)
- [SW2](configs/SW2.txt)

## Verification Commands
- `show vlan brief`
- `show interfaces trunk`
- `show ip interface brief`

## Next Step
- Enable inter-VLAN routing on the MLS (`ip routing` + SVIs) and set the
  default gateway on each VPC, so the two VLANs can communicate.

## What I Learned
- How to create VLANs and assign access ports.
- How 802.1Q trunk links carry multiple VLANs between switches.
- VLANs isolate traffic at Layer 2, so a Layer 3 device is needed for
  communication between them.

## Tools
- EVE-NG
- Cisco IOL (switches), VPCS (end devices)
