# GNS3 SOHO Lab Setup Guide

This guide turns the starter VLAN + OSPF design into a real step-by-step lab workflow.

## 1. Prerequisites

Install the following in your lab environment:

- GNS3
- A supported router image such as Cisco IOSv or IOSvL2
- VPCS or host appliances for client devices
- An internet-facing cloud or NAT appliance

## 2. Create the topology

Use the following nodes:

- 1 x NAT/Cloud
- 2 x routers
- 1 x L2 switch
- 3 x hosts (VPCS or custom guests)

Physical connections:

- NAT/Cloud -> EDGE-ROUTER (Gi0/0)
- EDGE-ROUTER (Gi0/1) -> CORE-ROUTER (Gi0/0)
- CORE-ROUTER (Gi0/1) -> SOHO-Switch (Gi0/24)
- SOHO-Switch Gi0/1 -> Office PC (VLAN 10)
- SOHO-Switch Gi0/2 -> Guest PC (VLAN 20)
- SOHO-Switch Gi0/3 -> Printer/Server (VLAN 30)

## 3. Configure the switch for VLANs

Use the file at `configs/soho-switch.cfg`.

Key ideas:

- Create VLAN 10, 20, and 30
- Put user-facing ports into access mode
- Uplink Gi0/24 should be a trunk port carrying VLAN 10, 20, and 30

## 4. Configure the core router

Use the file at `configs/core-router.cfg`.

This router acts as the LAN router and performs router-on-stick routing.

Important configuration points:

- `interface GigabitEthernet0/1.10` for VLAN 10
- `interface GigabitEthernet0/1.20` for VLAN 20
- `interface GigabitEthernet0/1.30` for VLAN 30
- OSPF Area 0 on the loopback / routed LAN interfaces

## 5. Configure the edge router

Use the file at `configs/edge-router.cfg`.

This router connects to the internet cloud and exchanges routes with the core router using OSPF.

Important configuration points:

- WAN interface receives DHCP from the NAT cloud
- LAN interface uses the inter-router link `10.0.0.1/30`
- OSPF Area 0 is configured for the transit network
- A default route is advertised into OSPF

## 6. Enable OSPF auto-routing

Once both routers are running:

1. Verify the `10.0.0.0/30` link is up
2. Ensure OSPF is enabled on both routers
3. Confirm the routers form an OSPF neighbor relationship
4. Confirm that LAN routes appear in the routing table

Useful verification commands:

```text
show ip ospf neighbor
show ip route ospf
show ip protocols
```

## 7. Assign host IPs

For VPCS or similar hosts, configure:

```text
PC1> ip 192.168.10.10/24 192.168.10.1
PC2> ip 192.168.20.10/24 192.168.20.1
Printer> ip 192.168.30.10/24 192.168.30.1
```

## 8. Test connectivity

Try these checks:

- PC1 should ping the core router gateway `192.168.10.1`
- PC2 should ping `192.168.20.1`
- Printer should ping `192.168.30.1`
- One VLAN host should be able to reach another VLAN through the core router
- The edge router should reach the internet/NAT cloud

## 9. Recommended enhancements

Once the base topology works, add:

- DHCP pools per VLAN
- ACLs for guest isolation
- NAT/PAT at the edge router
- DNS for internal services
- Security hardening

## 10. GitHub-ready project checklist

Before publishing:

- Confirm all configuration files are saved in `configs/`
- Verify the topology file is consistent with your appliance names
- Add screenshots or a simple topology diagram to the repo
- Update the README with the final lab steps
