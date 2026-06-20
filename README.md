# Deep in Net - Cisco Packet Tracer Project

A comprehensive exploration of networking concepts, device configuration, services, protocols, and the OSI model using **Cisco Packet Tracer (CPT)**.

---

## Project Structure

This repository contains the configuration files (`.pkt`) for all lab exercises and the corresponding documentation.

```console
.
├── ex01.pkt          # Exercise 1: Basic PC-to-PC connections
├── ex01.md           # Exercise 1: Detailed knowledge answers
├── ex02.pkt          # Exercise 2: Switch vs. Hub communication
├── ex02.md           # Exercise 2: Detailed knowledge answers
├── ex03.pkt          # Exercise 3: Network services (DHCP, DNS, HTTPS, FTP)
├── ex03.md           # Exercise 3: Detailed knowledge answers
├── ex04.pkt          # Exercise 4: Router implementation (Gateway) [To be completed]
├── ex05.pkt          # Exercise 5: Multiple subnets routing [To be completed]
├── ex06.pkt          # Exercise 6: Multi-router network architectures [To be completed]
├── ex07.pkt          # Exercise 7: Advanced subnet routing [To be completed]
├── ex08.pkt          # Exercise 8: Full network routing design [To be completed]
├── INSTRUCTIONS.md   # Original lab guidelines and requirements
└── README.md         # Project documentation (this file)
```

---

## Exercise 1: Peer-to-Peer Communication

### Architecture Overview
This exercise demonstrates direct link communication between pairs of host computers (`PC0` to `PC5`) using physical Ethernet cabling. 
- **PC0 & PC1**: Configured on a single link to communicate directly.
- **PC2 & PC3**: Configured on a single link to communicate directly.
- **PC4 & PC5**: Configured on a single link to communicate directly.

### Knowledge Learned

For detailed concepts, wiring standards, and answers to the questions for this exercise, refer to [ex01.md](ex01.md).

---

## Exercise 2: Local Area Networks (LAN) - Switches vs. Hubs

### Architecture Overview
This configuration isolates and contrasts the behavior of network hubs and switches under a local area network (LAN) topology.
- **Hub Network:** Multiple PCs connected to a central Hub device.
- **Switch Network:** Multiple PCs connected to a central Switch device.

### Knowledge Learned

For detailed concepts regarding switches and hubs, collision domains, and their OSI layers, refer to [ex02.md](ex02.md).

---

## Exercise 3: Network Infrastructure & Application Services

### Architecture Overview
A sophisticated client-server network integrating multiple services (DHCP, DNS, HTTPS, FTP) to automate address configuration and serve content.

#### Subnet & Device Information
*   **Default Network Segment:** `192.168.1.0/24` (Subnet Mask: `255.255.255.0`)
*   **DNS Server IP:** `192.168.1.99` (Static)
*   **Client PCs:** Dynamic IP allocation via DHCP.

### Service Configurations
1.  **DHCP Server:**
    *   Responsible for automatically assigning IP addresses, Subnet Masks, default gateways, and DNS server addresses to the client computers.
2.  **HTTPS Server:**
    *   Serves secure web content. Displaying a "hello" message.
    *   `HTTP` (port 80) service is **disabled**; only secure `HTTPS` (port 443) is enabled.
3.  **FTP Server:**
    *   File Transfer Protocol service.
    *   Configured user credentials:
        *   **Username:** `deepinnet`
        *   **Permissions:** `RWDNL` (Read, Write, Delete, Rename/Name, List).
4.  **DNS Server:**
    *   Performs domain name resolution.
    *   **A Record:** Maps domain `deep-in-net.local` to the IP `192.168.1.99`.
    *   **CNAME Record:** Alias record mapping `deep-in-net.com` to `deep-in-net.local`.
    *   Allows clients to access the HTTPS server using `https://deep-in-net.com`.

### Knowledge Learned

For detailed concepts regarding client-server architecture, protocols (DHCP, DNS, HTTP, HTTPS, FTP), port numbers, TCP vs. UDP, and OSI model layer mappings, refer to [ex03.md](ex03.md).

---

## Exercise 4: Basic Routing
*To be completed.*

---

## Exercise 5: Subnet Routing
*To be completed.*

---

## Exercise 6: Multi-Router Architectures
*To be completed.*

---

## Exercise 7: Advanced Subnetting
*To be completed.*

---

## Exercise 8: Complex Network Topology
*To be completed.*

---

## Bonus
*To be completed.*

---

## Audit Preparation & Calculations
To pass the project defense/audit, prepare for the following:
1.  **Manual Subnetting:** Learn to calculate subnets, usable IPs, broadcast addresses, and netmasks manually without tools.
2.  **OSI Model Mapping:** Be ready to map any networking device or protocol to its respective OSI layer.
3.  **Cisco Packet Tracer Recreation:** Practice building standard networks rapidly from scratch under timed conditions.
