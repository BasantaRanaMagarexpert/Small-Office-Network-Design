# Small Office Network Design – Cisco Packet Tracer

## Project Overview

This project simulates a small office network with two departments using Cisco Packet Tracer. The original `192.168.40.0/24` network is divided into two equal `/25` subnets. Each department is placed in its own IP network, and a router provides Layer 3 connectivity between the two networks.

> **Project level:** Beginner  
> **Tool:** Cisco Packet Tracer  
> **Main topics:** IPv4 addressing, subnetting, router interfaces, default gateways, and inter-subnet routing.

## Network Addressing Plan

The `/24` network is divided into two `/25` networks.

| Detail | Department 1 | Department 2 |
|---|---|---|
| Network address | `192.168.40.0/25` | `192.168.40.128/25` |
| Subnet mask | `255.255.255.128` | `255.255.255.128` |
| Usable host range | `192.168.40.1–192.168.40.126` | `192.168.40.129–192.168.40.254` |
| Broadcast address | `192.168.40.127` | `192.168.40.255` |
| Suggested default gateway | `192.168.40.1` | `192.168.40.129` |

Each `/25` subnet contains 128 total addresses and 126 usable host addresses.

## Implementation Summary

1. **Network planning and subnetting**
   - Started with `192.168.40.0/24`.
   - Divided it into two equal `/25` subnets, one for each department.

2. **Router interface addressing**
   - Department 1 router interface: `192.168.40.1/25`.
   - Department 2 router interface: `192.168.40.129/25`.
   - These interface addresses serve as the departments' default gateways.

3. **End-device addressing**
   - PCs are assigned addresses from the usable host range of their respective department.
   - Each PC uses subnet mask `255.255.255.128` and the correct departmental default gateway.

4. **Inter-subnet routing**
   - The router connects the two directly connected IP networks.
   - A device sending traffic to the other department forwards the traffic to its default gateway; the router then forwards it to the destination network.

## Example PC Addressing

The following are example host settings. Replace them with the exact addresses used in your Packet Tracer file if they differ.

| Device | IP address | Subnet mask | Default gateway |
|---|---|---|---|
| Department 1 PC | `192.168.40.2` | `255.255.255.128` | `192.168.40.1` |
| Department 2 PC | `192.168.40.130` | `255.255.255.128` | `192.168.40.129` |

## How to Open the Project

1. Install Cisco Packet Tracer.
2. Download `Small-Office-Network.pkt` from this repository.
3. Open Cisco Packet Tracer.
4. Select **File → Open** and choose the downloaded `.pkt` file.

## Verification and Testing

After opening the project, verify the configuration using:

- `ipconfig` on each PC to check its IP address, subnet mask, and default gateway.
- `show ip interface brief` on the router to check interface IP addresses and interface status.
- `ping` between PCs in different departments to test inter-subnet connectivity.

Add screenshots of your actual topology, router output, and successful ping tests to the `Screenshots/` folder once you have captured them. Only describe tests as successful after confirming them in Packet Tracer.

## Benefits and Practical Use

- Organizes devices into separate departmental IP networks.
- Makes IP address allocation easier to manage.
- Demonstrates how a router enables communication between different subnets.
- Provides a foundation for learning DHCP, VLANs, ACLs, and more advanced network design.

This is a learning simulation for a small office. Separate IP subnets provide logical segmentation, but do not by themselves enforce security isolation. ACLs or firewall policies would be needed to restrict traffic between departments.

## Skills Demonstrated

- IPv4 addressing
- `/24` to `/25` subnetting
- Subnet masks and host ranges
- Router interface configuration
- Default gateway configuration
- Basic inter-subnet routing
- Cisco Packet Tracer

## Future Improvements

Possible extensions for future versions:

- Configure DHCP for automatic IP assignment.
- Add VLANs using managed switches.
- Apply ACLs to control interdepartmental traffic.
- Document successful connectivity tests.
- Add a network diagram and configuration screenshots.

---

**Author:** Basanta Rana Magar  
**Purpose:** Beginner networking practice and portfolio project.
