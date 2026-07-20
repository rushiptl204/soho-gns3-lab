# SOHO Network for GNS3

This project provides a practical SOHO (small office/home office) network design for GNS3 with VLAN segmentation and OSPF auto-routing.

## Topology

- Internet/NAT cloud
- Edge router for WAN access
- Core router for VLAN routing
- Layer 2 switch supporting VLAN trunking
- Office PC in VLAN 10
- Guest PC in VLAN 20
- Printer/server host in VLAN 30

## Suggested GNS3 node types

- Router: Cisco IOSv or another router image you already have
- Switch: Cisco IOSvL2 or any supported L2 switch image
- Hosts: VPCS or generic Linux/Windows hosts

## Files

- `soho-topology.gns3` — updated topology template with two routers
- `configs/edge-router.cfg` — WAN router OSPF configuration
- `configs/core-router.cfg` — VLAN-aware core router using router-on-stick
- `configs/soho-switch.cfg` — VLAN trunk and switchport segmentation

## Design goals

- Keep the design realistic for a small office/home office deployment
- Provide internet access through a NAT/cloud edge
- Segment the LAN into separate VLANs for office, guest, and printer traffic
- Use OSPF to automatically exchange routes between the edge and core routers
- Add DHCP services per VLAN
- Add guest traffic isolation with ACLs
- Add NAT/PAT on the edge router for outbound internet access

## VLAN layout

- VLAN 10: Office / Admin subnet: 192.168.10.0/24
- VLAN 20: Guest subnet: 192.168.20.0/24
- VLAN 30: Printer / Shared Services subnet: 192.168.30.0/24

## OSPF design

- OSPF Area 0 is used for the router-to-router route exchange
- The edge router advertises the default route toward the NAT cloud
- The core router receives and propagates the routed LAN subnets

## Notes

Replace the node images and interfaces with whichever GNS3 appliance images are available in your lab. The example configs are intentionally simple and meant to be a good starting point for a polished GitHub-ready lab later.
