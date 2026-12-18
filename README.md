# SupportNet – Small Business Network Infrastructure

## Project Overview

SupportNet is a simulated small business network designed and implemented using Cisco Packet Tracer. The project demonstrates VLAN segmentation, switch configuration, 802.1Q trunking, inter-VLAN routing and network connectivity troubleshooting.

The network consists of three departments: Human Resources (HR), Finance and Information Technology (IT).

## Technologies and Tools

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch
- Cisco IOS CLI
- IPv4 Addressing
- IEEE 802.1Q
- VLANs
- Router-on-a-Stick

## Network Topology

![Network Topology](01_Network_Topology.png.png)

The network consists of one router, one managed switch and six end-user computers distributed across three departments.

## IP Addressing Scheme

| Department | VLAN | Network | Default Gateway |
|---|---|---|---|
| HR | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Finance | 20 | 192.168.20.0/24 | 192.168.20.1 |
| IT | 30 | 192.168.30.0/24 | 192.168.30.1 |

## VLAN Configuration

Three VLANs were created and assigned to dedicated switch access ports to logically separate departmental networks.

![VLAN Configuration](02_VLAN_Configuration.png.png)

## Trunk Configuration

An 802.1Q trunk was configured between the switch and router to carry traffic from VLANs 10, 20 and 30.

![Trunk Configuration](03_Trunk_Configuration.png.png)

## Inter-VLAN Routing

Router-on-a-Stick was implemented using three router subinterfaces, enabling communication between departmental networks.

![Inter-VLAN Routing](04_Inter_VLAN_Routing.png.png)

## Connectivity Testing

Network connectivity was verified using ICMP ping tests.

| Test | Final Packet Loss | Result |
|---|---|---|
| HR to HR | 0% | Passed |
| HR to Finance | 0% | Passed |
| HR to IT | 0% | Passed |
| Finance to IT | 0% | Passed |

Initial ping timeouts were observed during testing, consistent with ARP resolution. Repeat tests confirmed successful communication.

![Connectivity Testing](05_Connectivity_Testing.png.png)

## Skills Demonstrated

- Network design and implementation
- Cisco IOS configuration
- VLAN segmentation
- Switch port configuration
- 802.1Q trunking
- Inter-VLAN routing
- IPv4 addressing and subnetting
- Network troubleshooting
- Connectivity verification
- Technical documentation

## How to Run the Project

1. Download the SupportNet_project.pkt file from this repository.
2. Open the file using Cisco Packet Tracer.
3. Inspect the router and switch configurations.
4. Perform ping tests between computers to verify network connectivity.

## Future Enhancements

- Access Control Lists (ACLs)
- DHCP configuration
- Port security
- Secure remote management using SSH

## Project Status

Completed and functionally tested as a personal networking portfolio project.

## Author

Fortunate Sidwala

Information Technology | Networking | IT Support | Data Analytics
