# SOHO GNS3 Topology Diagram

```text
                           [Internet / NAT Cloud]
                                      |
                                      |
                               EDGE-ROUTER
                                      |
                               10.0.0.0/30
                                      |
                               CORE-ROUTER
                                      |
                         -------------------------------
                         |                             |
                      SOHO-SWITCH                   VLAN 10
                         |                             |   Office PC
                    VLAN 10/20/30                     |
                         |
                    --------------------------
                    |   |    |                |
                 VLAN10 VLAN20 VLAN30        
                 Office Guest Printer/Server
```

## Device roles

- EDGE-ROUTER: WAN edge, DHCP from NAT, OSPF default route
- CORE-ROUTER: LAN routing, VLAN subinterfaces, OSPF area 0
- SOHO-SWITCH: VLAN-aware access/trunk segmentation
- Office PC: VLAN 10
- Guest PC: VLAN 20
- Printer/Server: VLAN 30
