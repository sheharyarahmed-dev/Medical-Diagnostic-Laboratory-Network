# Medical Diagnostic Laboratory Network

A secure network for a diagnostic company with two sample collection
centers, a head office and a laboratory, built in Cisco Packet Tracer.

![Network topology](Medical_Diagnostic_Laboratory_Network_Topology.png)

## Devices
- 5 Cisco 2911 routers
- 4 Cisco 2960 switches
- 12 PCs and 3 servers

## Features
- VLANs and inter-VLAN routing (router-on-a-stick)
- OSPF, static routing and route redistribution
- DHCP with DHCP relay
- DNS and HTTP (reports portal and sample upload portal)
- PAT for internet access
- Extended ACLs that block collection centers from the admin network
- Backup path through OSPF if the R1-R3 link fails

## How to open
Download the .pkt file and open it in Cisco Packet Tracer.
