# VLAN Segmentation with Router-on-a-Stick (Packet Tracer)

## Objective
Design a small 2-tier network with three departments (IT, HR, Finance)
separated by VLANs, with inter-VLAN routing done by a router
(Router-on-a-Stick).

## Topology
![Topology](images/topology.png)

- 1 x Router (Cisco 2911): R1
- 1 x Multilayer switch (3560): MLS (core, used as a Layer 2 switch only)
- 2 x Access switches (2960): SW1, SW2
- 6 x PCs

The access switches are not connected to each other. Each one connects
only to the core (MLS).

## VLAN Table
| VLAN ID | Name       | Subnet           | Gateway (R1)  |
|---------|------------|------------------|---------------|
| 10      | IT         | 192.168.10.0/24  | 192.168.10.1  |
| 20      | HR         | 192.168.20.0/24  | 192.168.20.1  |
| 30      | Finance    | 192.168.30.0/24  | 192.168.30.1  |
| 99      | Management | 192.168.99.0/24  | 192.168.99.1  |

## Port Assignment
| Device | Port   | Connected To | Mode   | VLAN |
|--------|--------|--------------|--------|------|
| R1     | Gi0/0  | MLS Gi0/1    | Trunk (subinterfaces .10 .20 .30 .99) | - |
| MLS    | Gi0/1  | R1 Gi0/0     | Trunk  | -    |
| MLS    | Fa0/1  | SW1 Fa0/24   | Trunk  | -    |
| MLS    | Fa0/2  | SW2 Fa0/24   | Trunk  | -    |
| SW1    | Fa0/24 | MLS Fa0/1    | Trunk  | -    |
| SW1    | Fa0/2  | PC1          | Access | 10   |
| SW1    | Fa0/3  | PC2          | Access | 20   |
| SW1    | Fa0/4  | PC3          | Access | 30   |
| SW2    | Fa0/24 | MLS Fa0/2    | Trunk  | -    |
| SW2    | Fa0/2  | PC4          | Access | 10   |
| SW2    | Fa0/3  | PC5          | Access | 20   |
| SW2    | Fa0/4  | PC6          | Access | 30   |

All trunks allow only VLANs `10,20,30,99`.

## PC Addressing
| PC  | VLAN | IP             | Gateway      |
|-----|------|----------------|--------------|
| PC1 | 10   | 192.168.10.11  | 192.168.10.1 |
| PC4 | 10   | 192.168.10.12  | 192.168.10.1 |
| PC2 | 20   | 192.168.20.11  | 192.168.20.1 |
| PC5 | 20   | 192.168.20.12  | 192.168.20.1 |
| PC3 | 30   | 192.168.30.11  | 192.168.30.1 |
| PC6 | 30   | 192.168.30.12  | 192.168.30.1 |

## What I Configured
1. Created VLANs 10, 20, 30 and 99 on all three switches.
2. Set the PC ports as access ports, each in its VLAN.
3. Set all uplinks as 802.1Q trunks with an allowed VLAN list
   (only the VLANs that are needed).
4. Configured Router-on-a-Stick on R1: one subinterface per VLAN
   (`encapsulation dot1Q <id>` + gateway IP).

## Verification
Commands used:
- `show vlan brief`
- `show interfaces trunk`
- `show ip interface brief` (R1)

### Screenshots
**VLANs**

![VLAN brief](images/vlan-brief.png)

**Trunks on MLS**

![Trunk MLS](images/trunk-mls.png)

**Router subinterfaces**

![R1 interfaces](images/r1-interfaces.png)

**Inter-VLAN ping**

![Inter-VLAN ping](images/ping-inter-vlan.png)

## Test Results
| From | To | Expected | Result |
|------|----|----------|--------|
| PC1 (VLAN 10) | PC4 (VLAN 10) | Success | Success (TTL=128, no router) |
| PC1 (VLAN 10) | 192.168.10.1 (gateway) | Success | Success (TTL=255) |
| PC1 (VLAN 10) | PC2 (VLAN 20) | Success | Success (TTL=127, via R1) |
| PC1 (VLAN 10) | PC6 (VLAN 30) | Success | Success (TTL=127, via R1) |

The TTL drops from 128 to 127 when traffic crosses VLANs, which shows
the packet went through the router. The first ping sometimes times out
because of ARP; this is normal.

## Device Configs
- [R1](configs/R1.txt)
- [MLS](configs/MLS.txt)
- [SW1](configs/SW1.txt)
- [SW2](configs/SW2.txt)

## Next Steps
- Management VLAN: IP addresses on VLAN 99 for the switches.
- Hardening: shut down unused ports and disable DTP with
  `switchport nonegotiate`.

## What I Learned
- VLANs must exist on every switch the traffic passes through.
- Trunks should be configured manually, with an allowed VLAN list.
- Router-on-a-Stick uses one trunk link with one subinterface per VLAN.

## Tools
- Cisco Packet Tracer
