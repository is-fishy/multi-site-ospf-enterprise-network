# Multi-Site OSPF Enterprise Network

## Overview
This project models a small multi-site enterprise network consisting of an HQ site and two remote branch offices (Rawalpindi and Lahore), connected over a routed backbone using OSPF. Each site follows departmental network segmentation with VLANs, and the network provides centralized DNS, HTTP, FTP, and Email services accessible from every site.

## Topology
- **HQ Site** — core router (2911) connecting to an L3 distribution switch and branch links; hosts centralized DNS, HTTP, FTP, and Email servers; VLANs for IT, HR, MGMT, and Sales
- **Rawalpindi Site (Branch-A)** — router + L3 switch; VLANs for MGMT and Sales
- **Lahore Site (Branch-B)** — router + L3 switch; VLANs for MGMT and Sales
- **Backbone links** — HQ–Rawalpindi (14.1.1.0/30), HQ–Lahore (13.1.1.0/30), Rawalpindi–Lahore (12.1.1.0/30)

## Features Implemented
- Multi-area OSPF routing tying all three sites into a single backbone
- VLAN segmentation per department at every site (IT, HR, MGMT, Sales)
- Inter-VLAN routing via L3 switching (SVI)
- DHCP scoped per department/VLAN
- Centralized DNS, HTTP, FTP, and Email servers reachable from every site
- End-to-end connectivity verified across HQ and both branches

## Verification
- OSPF neighbor adjacencies and routing tables confirmed on all routers
- VLAN and trunk configurations verified per site
- DHCP bindings confirmed for client devices
- Full connectivity tested between HQ, Branch-A, and Branch-B, including access to centralized servers

## Screenshots

### Topology
**Full network topology across HQ, Rawalpindi, and Lahore sites**
![Network Topology Overview](network-topology-overview.png)

### OSPF Verification
**OSPF neighbor adjacency table on HQ router**
![OSPF Neighbor Table](ospf-neighbor-table.png)

**OSPF routes learned across the backbone**
![OSPF Routing Table](ospf-routing-table.png)

**OSPF-enabled interfaces summary**
![OSPF Interface Configuration](ospf-interface-configuration.png)

**OSPF process and network statement configuration**
![OSPF Process Configuration](ospf-process-configuration.png)

### VLAN & Switching
**VLAN configuration on the HQ switch**
![VLAN Configuration HQ](vlan-configuration-hq.png)

**VLAN configuration on the Rawalpindi switch**
![VLAN Configuration Branch A](vlan-configuration-branch-a.png)

**VLAN configuration on the Lahore switch**
![VLAN Configuration Branch B](vlan-configuration-branch-b.png)

**Trunk interface configuration on the HQ switch**
![Trunk Configuration](trunk-configuration.png)

### Inter-VLAN Routing
**Interface status summary on the HQ router/switch**
![Interface Status HQ](interface-status-hq.png)

**SVI configuration for inter-VLAN routing**
![SVI Configuration](svi-configuration.png)

### DHCP
**DHCP pool configuration per VLAN**
![DHCP Pool Configuration](dhcp-pool-configuration.png)

**Active DHCP client bindings**
![DHCP Bindings](dhcp-bindings.png)

### Connectivity Tests
**Connectivity test from a client PC to centralized servers**
![Server Connectivity Test](server-connectivity-test.png)

**Connectivity test between a branch PC and an HQ PC**
![Branch to HQ Connectivity](branch-to-hq-connectivity.png)

**Connectivity test between Rawalpindi and Lahore PCs**
![Inter-Branch Connectivity](inter-branch-connectivity.png)

**DNS resolution test from a client PC**
![DNS Resolution Test](dns-resolution-test.png)

## Author
Ibraheem

## License
Open for academic and learning purposes.
