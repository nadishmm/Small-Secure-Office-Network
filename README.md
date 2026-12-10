 Small Office Network Design, Implementation and Security Using Cisco Packet Tracer

## 1. Project Overview

This project demonstrates the design, implementation, configuration, and security of a small office network using **Cisco Packet Tracer**.

The network consists of two separate departments, HR and IT, connected through a managed switch and a router. VLANs are used to logically segment the departments, while Inter-VLAN Routing enables communication between them.

Network security is implemented using Access Control Lists (ACLs), SSH remote management, router password protection, and switch port security.

This project simulates a practical small-office networking environment and demonstrates essential networking and IT infrastructure concepts.

## 2. Project Objectives

- Design and implement a small office network.
- Configure VLANs for departmental network segmentation.
- Configure 802.1Q trunking between the switch and router.
- Implement Inter-VLAN Routing using Router-on-a-Stick.
- Configure IPv4 addressing and default gateways.
- Implement ACLs to control communication between VLANs.
- Configure SSH for secure remote router management.
- Secure router access using passwords.
- Implement switch port security to prevent unauthorized device connections.
- Perform network connectivity testing and troubleshooting.

## 3. Network Topology

### Network Components

| Device | Quantity |
|---|---:|
| Cisco Router (2911) | 1 |
| Cisco Switch (2960) | 1 |
| PCs | 4 |

### Network Architecture

- The switch connects all four PCs.
- VLAN 10 represents the HR Department.
- VLAN 20 represents the IT Department.
- A trunk link connects the switch to the router.
- Router subinterfaces provide default gateways for both VLANs.
- ACLs control communication between the departments.

## 4. IP Addressing and VLAN Configuration

### VLAN and Subnet Details

| Department | VLAN ID | Network Address | Default Gateway |
|---|---:|---|---|
| HR Department | 10 | 192.168.10.0/24 | 192.168.10.1 |
| IT Department | 20 | 192.168.20.0/24 | 192.168.20.1 |

### PC IP Address Configuration

| Device | Department | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC0 | HR | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | HR | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| PC2 | IT | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | IT | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |

## 5. Technologies and Configurations Implemented

### 5.1 VLAN Configuration

- Created VLAN 10 for the HR Department.
- Created VLAN 20 for the IT Department.
- Assigned switch access ports to their respective VLANs.
- Implemented logical network segmentation.

### 5.2 Trunk Configuration

- Configured an IEEE 802.1Q trunk connection between the switch and router.
- Enabled multiple VLANs to communicate with the router through a single physical connection.
- Used a trunk port to carry VLAN 10 and VLAN 20 traffic.

### 5.3 Inter-VLAN Routing

Implemented **Router-on-a-Stick** to enable communication between different VLANs.

Configured router subinterfaces:

| Router Interface | VLAN | IP Address |
|---|---:|---|
| G0/0.10 | 10 | 192.168.10.1 |
| G0/0.20 | 20 | 192.168.20.1 |

Each subinterface acts as the default gateway for its respective VLAN.

### 5.4 Access Control Lists (ACLs)

Configured an Extended ACL to control communication between the HR and IT departments.

**Security Policy:**

| Source | Destination | Action |
|---|---|---|
| HR (VLAN 10) | IT (VLAN 20) | Deny |
| IT (VLAN 20) | HR (VLAN 10) | Permit |
| HR (VLAN 10) | HR (VLAN 10) | Permit |
| IT (VLAN 20) | IT (VLAN 20) | Permit |

**ACL Configuration:**

```cisco
ip access-list extended HR_FILTER
deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
permit ip any any
exit

interface gigabitEthernet 0/0.10
ip access-group HR_FILTER in
exit
```

The ACL is applied inbound on the VLAN 10 router subinterface to block traffic originating from HR and destined for IT.

### 5.5 SSH Remote Management

Configured Secure Shell (SSH) for encrypted remote router administration.

Implemented:

- Local username and password authentication.
- Domain name configuration.
- RSA key generation.
- SSH version 2.
- VTY line authentication using local credentials.
- Restricted remote management to SSH.

### 5.6 Router Security

Implemented basic router security configurations:

- Configured an enable secret password.
- Protected console access with a password.
- Enabled password encryption service for supported plaintext line passwords.
- Configured a login warning banner.
- Saved configurations to startup configuration.

### 5.7 Switch Port Security

Configured port security on switch access ports to prevent unauthorized devices from connecting to the network.

Implemented:

- Enabled port security on access interfaces.
- Configured a maximum of one secure MAC address per port.
- Enabled sticky MAC address learning.
- Configured violation mode as shutdown.
- Tested unauthorized device detection.

## 6. Network Verification and Testing

The following tests and verification procedures were used to check network functionality and security.

| Test | Expected Result |
|---|---|
| Communication between HR PCs | Successful |
| Communication between IT PCs | Successful |
| HR to IT communication | Blocked by ACL |
| IT to HR communication | Allowed |
| SSH remote router access | Successful with valid credentials |
| Unauthorized device connection | Port security violation |
| VLAN assignment verification | Correct VLAN membership |
| Trunk verification | Trunk link operational |

### Important Verification Commands

| Purpose | Cisco IOS Command |
|---|---|
| View VLAN configuration | `show vlan brief` |
| View trunk interfaces | `show interfaces trunk` |
| View router interfaces | `show ip interface brief` |
| View routing table | `show ip route` |
| View ACL configuration | `show access-lists` |
| View interface ACL application | `show ip interface g0/0.10` |
| View port security status | `show port-security` |
| View secure MAC addresses | `show port-security address` |
| Verify SSH status | `show ip ssh` |
| Save configuration | `copy running-config startup-config` |

## 7. Skills Demonstrated

- Computer Networking Fundamentals
- IPv4 Addressing and Subnetting
- VLAN Configuration and Management
- IEEE 802.1Q Trunking
- Inter-VLAN Routing
- Router-on-a-Stick Configuration
- Extended Access Control Lists
- SSH Remote Administration
- Router Security Configuration
- Switch Port Security
- MAC Address Learning
- Network Connectivity Testing
- Network Troubleshooting
- Cisco IOS Command-Line Interface (CLI)

## 8. Software and Tools Used

- **Cisco Packet Tracer** – Network design, configuration, simulation, and testing.

## 9. Project Files

The Cisco Packet Tracer simulation file (`.pkt`) is included in this repository.

Download the project file and open it using Cisco Packet Tracer to explore the network topology, device configurations, and connectivity tests.

## 10. Conclusion

This project demonstrates the design and implementation of a segmented and secured small office network using Cisco Packet Tracer.

It combines VLAN segmentation, 802.1Q trunking, Router-on-a-Stick Inter-VLAN Routing, Extended ACLs, SSH remote management, router password security, and switch port security.

Through this project, practical knowledge of Cisco networking devices, network configuration, access control, security implementation, and troubleshooting was developed.
