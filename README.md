# Network Design and Simulation for a Critical Large Hospital

## 📌 Project Overview
This project presents a comprehensive network design and simulation for a large-scale hospital environment. Developed as part of the Computer Networks coursework, the project focuses on building a highly available, secure, and scalable infrastructure. 

The topology connects a Main Site (comprising two main buildings and a dedicated IT/Data Center block) with two auxiliary branches (DBP Site and BHTQ Site). 

## 🏗 Network Architecture
The network is built on a hierarchical **Extended Star Topology** utilizing three primary layers:
* **Core Layer:** Handles high-speed routing between the main site, branch sites, and the external internet.
* **Distribution Layer:** Utilizes Layer-3 switches for inter-VLAN routing, policy enforcement (ACLs), and traffic aggregation with built-in redundancy.
* **Access Layer:** Deploys Layer-2 switches to connect endpoints (workstations, medical devices, IP cameras) and provides Power over Ethernet (PoE) for wireless access points.

## ✨ Key Features
* **Security & Micro-segmentation:** Implements a Cisco ASA perimeter firewall to establish distinct security zones: Outside (Internet), DMZ (Public-facing Web and Mail Servers), and Inside (Internal LAN and Server Farm). Internal traffic is strictly segmented using VLANs and Access Control Lists (ACLs) to isolate guest traffic from critical medical data.
* **High Availability & WAN Connectivity:** Features load-balanced dual DSL connections for internet access. Remote sites are connected via dedicated leased lines with SD-WAN/VPN capabilities ensuring secure data flows.
* **Scalability:** The IP addressing scheme and hardware selection are designed to accommodate a projected 20% growth in network load and user base over the next five years.
* **IoT & Surveillance Integration:** Includes a fully simulated CCTV system utilizing PoE IP cameras managed by a centralized NVR server.

## ⚙️ Technologies & Simulated Equipment
The entire infrastructure is modeled and validated using **Cisco Packet Tracer**.
* **Routing:** Cisco ISR 4331, Cisco PT-Empty Routers (equipped with Gigabit Ethernet and Smart Serial modules).
* **Switching:** Cisco Catalyst 3650 Series (Layer 3) and Cisco Catalyst 2960 Series (Layer 2).
* **Security:** Cisco ASA 5506-X Adaptive Security Appliance.
* **Wireless:** Cisco 3504 Wireless Controller and Cisco 3702i Lightweight Access Points.
* **Protocols & Services:** IPv4, DHCP, NAT, DNS, HTTP/HTTPS, ICMP, VLAN (802.1Q).

## 🚀 Testing & Verification
The simulation has successfully passed several functional tests, including:
* Dynamic IP allocation via DHCP for wired and wireless clients.
* Successful ICMP ping tests for inter-VLAN routing and site-to-site WAN communication.
* Verification of security policies (e.g., Guest Wi-Fi clients are successfully blocked from accessing internal hospital LANs).
* Successful NAT translation for external internet access (e.g., accessing Google) and public access to the DMZ Web Server.
