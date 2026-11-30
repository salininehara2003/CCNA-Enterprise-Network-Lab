# CCNA Mega Lab – Enterprise Network Design and Configuration

## 📌 Project Overview

The **CCNA Mega Lab** is a practical enterprise networking project developed using Cisco Packet Tracer. It focuses on designing, implementing, configuring, and troubleshooting a multi-site enterprise network environment.

This project demonstrates practical knowledge of Cisco networking technologies, including routing, switching, VLAN segmentation, WAN connectivity, network security, and redundancy mechanisms.

The main objective is to apply theoretical CCNA concepts to a realistic enterprise network infrastructure.

## 🎯 Project Objectives

- Design and implement a multi-site enterprise network topology.
- Configure VLANs and trunk links for network segmentation.
- Implement inter-VLAN routing.
- Configure static and dynamic routing protocols.
- Establish communication between geographically distributed branches.
- Implement network redundancy and high availability.
- Configure network security using Access Control Lists.
- Practice network troubleshooting and verification.

## 🏗️ Network Architecture

The simulated enterprise network includes the following locations:

| Location | Description |
|---|---|
| Colombo | Head Office and Central Data Centre |
| Kandy | Branch Office |
| Galle | Branch Office |
| ISP Network | Simulated Internet connectivity |

Each location contains networking devices such as routers, switches, and end devices to simulate a realistic enterprise environment.

## 🛠️ Technologies and Tools

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer 9.0 | Network simulation |
| VLANs | Network segmentation |
| Inter-VLAN Routing | Communication between VLANs |
| Static Routing | Manual route configuration |
| OSPF | Dynamic routing |
| EIGRP | Dynamic routing |
| DHCP | Automatic IP address allocation |
| NAT / PAT | Network address translation |
| ACLs | Network traffic filtering |
| STP / RSTP | Loop prevention |
| EtherChannel | Link aggregation |
| HSRP / VRRP | Gateway redundancy |

## ⚙️ Key Implementations

### 1. VLAN Configuration
- Created VLANs for different departments.
- Assigned switch ports to appropriate VLANs.
- Configured trunk links between switches.
- Implemented VLAN segmentation.

### 2. Inter-VLAN Routing
- Configured communication between different VLANs.
- Implemented router-on-a-stick and/or Layer 3 switching where applicable.

### 3. Routing Configuration
- Configured static routing.
- Implemented dynamic routing protocols.
- Explored OSPF and EIGRP.
- Verified routing table entries and network connectivity.

### 4. WAN Connectivity
- Established communication between head office and branch offices.
- Configured routing between multiple sites.
- Simulated ISP connectivity.

### 5. Network Redundancy
- Configured Spanning Tree Protocol.
- Explored Rapid Spanning Tree Protocol.
- Implemented EtherChannel.
- Explored first-hop redundancy mechanisms.

### 6. Network Security
- Configured Standard and Extended ACLs.
- Implemented NAT/PAT.
- Applied basic network traffic filtering policies.

### 7. Network Services
- Configured DHCP services.
- Implemented automatic IP address allocation.
- Tested connectivity between different network segments.

## 🧪 Testing and Verification

Network configurations are verified using Cisco IOS commands.

| Command | Purpose |
|---|---|
| `show ip interface brief` | Check interface status |
| `show ip route` | Verify routing table |
| `show vlan brief` | Verify VLAN configuration |
| `show interfaces trunk` | Check trunk links |
| `show ip ospf neighbor` | Verify OSPF neighbors |
| `show etherchannel summary` | Check EtherChannel |
| `show spanning-tree` | Verify STP |
| `show access-lists` | Verify ACL configurations |
| `ping` | Test network connectivity |
| `tracert` | Trace packet paths |


## 📚 Learning Outcomes

- Practical experience in enterprise network design.
- Understanding Cisco router and switch configurations.
- Knowledge of VLANs and inter-VLAN routing.
- Experience with static and dynamic routing.
- Understanding WAN connectivity.
- Knowledge of network security and redundancy.
- Improved network troubleshooting skills.

## 🚀 Future Improvements

- Integrate network monitoring solutions.
- Explore network automation using Python.
- Implement advanced network security configurations.
- Expand the network with additional branch offices.
- Explore more advanced enterprise networking technologies.

## 💻 Project Details

| Category | Details |
|---|---|
| Project Name | CCNA Mega Lab |
| Domain | Computer Networking |
| Tool | Cisco Packet Tracer 9.0 |
| Focus Area | Routing and Switching |
| Project Type | Practical Networking Project |

## 👩‍💻 Author

**Salini Nehara**

Undergraduate – Bachelor of Information and Communication Technology (Hons)  
Faculty of Technology  
University of Sri Jayewardenepura

**Area of Interest:** Network Engineering | Computer Networking | Cybersecurity

---


