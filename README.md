CCNA Mega Lab – Enterprise Network Design and Configuration

📌 Project Overview

The CCNA Mega Lab is a comprehensive enterprise network simulation project developed using Cisco Packet Tracer 9.0. The project focuses on designing, configuring, and troubleshooting a multi-site enterprise network by implementing fundamental and advanced networking concepts covered in the Cisco CCNA curriculum.

The lab simulates a realistic enterprise network environment with multiple departments, VLAN segmentation, inter-VLAN communication, dynamic routing, WAN connectivity, and network redundancy.

🎯 Project Objectives

Design a scalable enterprise network topology.

Implement VLANs for network segmentation.

Configure inter-VLAN routing for communication between departments.

Implement dynamic routing protocols.

Establish WAN connectivity between multiple sites.

Configure network redundancy and improve availability.

Implement network security using Access Control Lists (ACLs).

Practice network troubleshooting and verification.

🛠️ Technologies and Tools

Technology

Purpose

Cisco Packet Tracer 9.0

Network simulation

Cisco Routers

Routing and WAN connectivity

Cisco Switches

LAN connectivity and VLAN management

VLANs

Network segmentation

Inter-VLAN Routing

Communication between VLANs

OSPF / EIGRP

Dynamic routing

Static Routing

Manual route configuration

DHCP

Automatic IP address allocation

NAT / PAT

Network address translation

ACLs

Traffic filtering and access control

STP / RSTP

Layer 2 loop prevention

EtherChannel

Link aggregation

HSRP / VRRP

Gateway redundancy

🏗️ Network Architecture

The simulated enterprise network consists of:

Head Office – Colombo: Central network infrastructure and data centre.

Branch Office – Kandy: Remote branch network.

Branch Office – Galle: Remote branch network.

Internet Connectivity: Simulated ISP connections for external connectivity.

Data Centre: Centralized servers and network services.

Each site contains routers, switches, and end devices connected through an appropriate network architecture.

⚙️ Key Implementations

1. VLAN Configuration

Created multiple VLANs for departmental segmentation.

Assigned switch ports to appropriate VLANs.

Configured trunk links between switches.

2. Inter-VLAN Routing

Implemented communication between different VLANs.

Configured router-on-a-stick or Layer 3 routing where applicable.

3. Routing Configuration

Configured static and dynamic routing.

Implemented OSPF and EIGRP routing concepts.

Established communication between different network segments.

4. WAN Connectivity

Connected geographically distributed branch offices.

Configured routing between headquarters and branch networks.

Simulated ISP connectivity.

5. Network Redundancy

Implemented STP/RSTP to prevent Layer 2 switching loops.

Configured EtherChannel for link aggregation.

Explored first-hop redundancy mechanisms.

6. Network Security

Implemented Standard and Extended ACLs.

Configured NAT/PAT for address translation.

Applied basic network access control policies.

7. Network Services

Configured DHCP for automatic IP address assignment.

Verified connectivity between network devices.

Tested communication across different network segments.

🧪 Testing and Verification

The following commands and tools are used to verify network configurations:

ping – Test connectivity between devices.

tracert – Identify the path taken by packets.

show ip route – Verify routing table entries.

show vlan brief – Verify VLAN configurations.

show interfaces trunk – Verify trunk connections.

show ip ospf neighbor – Verify OSPF neighbor relationships.

show etherchannel summary – Verify EtherChannel status.

show spanning-tree – Verify STP operation.

show access-lists – Verify ACL configurations.
