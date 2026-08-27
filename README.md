# DevSolutions — Enterprise Network Infrastructure Project

## 📌 Description

This project was developed as a practical **enterprise network infrastructure laboratory using Cisco Packet Tracer**, based on a fictional company called **DevSolutions**.

The objective was to design and configure a complete corporate network environment, integrating **network segmentation, IP addressing, routing, network services, security, redundancy, VoIP, and Internet connectivity**.

The simulated infrastructure represents different departments of the company, each organized into separate VLANs according to their functions and access requirements.

The project also focuses on implementing basic **network security and hardening practices**, including the use of ACLs to control communication between departments and the isolation and shutdown of unused switch ports.

---

## 🛠 Technologies

* Cisco Packet Tracer
* IPv4
* IPv6
* VLAN
* DHCP
* DNS
* Dynamic Routing
* NAT
* ACL (Access Control List)
* VoIP
* Intranet
* Internet Access
* Network Segmentation
* Network Redundancy
* Switch Port Hardening

---

## 🏢 Project Structure

The project includes:

* Multiple departmental VLANs
* IPv4 addressing
* IPv6 addressing
* DHCP for automatic IP address assignment
* DNS for name resolution
* Dynamic routing between networks
* NAT for Internet access
* Redundant Internet connectivity
* ACLs for traffic control between VLANs
* VoIP infrastructure
* Internal Intranet services
* Dedicated management infrastructure
* Hardening of unused switch ports

---

## 🌐 Network Topology

<img width="1589" height="521" alt="Topology" src="https://github.com/user-attachments/assets/1ac5fbcb-e27f-41d9-a049-31442f6aae85" />


---

## 🔀 Network Segmentation

The network was divided into different VLANs according to the company's departments.

| VLAN    | Department                | Network         |
| ------- | ------------------------- | --------------- |
| VLAN 10 | Reception                 | 192.168.10.0/24 |
| VLAN 20 | Administration            | 192.168.20.0/24 |
| VLAN 30 | Finance                   | 192.168.30.0/24 |
| VLAN 99 | Unused Ports              | —               |


---

## 🔐 Network Security

Security policies were implemented using **Access Control Lists (ACLs)** to control communication between different network segments.

The ACL configuration prevents the **Reception VLAN (VLAN 10)** from communicating with the **Administration (VLAN 20)** and **Finance (VLAN 30)** networks.

This approach demonstrates how ACLs can be used to implement access-control policies between departments while maintaining the required network connectivity.

---

## 🛡️ Switch Port Hardening

As part of the network security configuration, unused switch ports were assigned to **VLAN 99** and administratively disabled using the `shutdown` command.

This reduces the risk of unauthorized devices being connected to unused physical ports and demonstrates a basic **switch hardening** practice.

---

## 🔄 Routing and Redundancy

The project uses **dynamic routing** to enable communication between different networks and provide a scalable routing architecture.

The Internet connectivity was designed with **operator redundancy**, providing an alternative path in case the primary connection becomes unavailable.


---

## 🌍 Internet and Intranet

The infrastructure provides access to both internal and external resources.

**NAT (Network Address Translation)** was configured to allow private internal networks to access the simulated Internet.

The network also includes internal servers representing **Intranet services**, allowing users within the company to access internal resources.

---

## ☎️ VoIP

The project also includes an integrated **Voice over IP (VoIP)** environment.

IP phones were connected to the network infrastructure, demonstrating the integration of voice communication into the corporate network.

---

## 🎯 Project Objective

The main objective of this project was to consolidate practical knowledge of **enterprise network infrastructure**, combining connectivity, segmentation, security, redundancy, and network services in a single simulated environment.

The project demonstrates the implementation of a structured corporate network using **Cisco Packet Tracer**, with an emphasis on:

* Network segmentation
* Routing
* Security
* Availability
* Network services
* Infrastructure organization
* Basic network hardening

This laboratory was also an opportunity to go beyond basic network configuration and explore how different technologies can work together to build a more complete enterprise network environment.

---

## 👩‍💻 Author

**Érika Henrichs Ribeiro da Cruz**

IT professional transitioning to Network Infrastructure and Technical Support.

* LinkedIn: [www.linkedin.com/in/érika-henrichs-ribeiro-da-cruz-7a97a9344](http://www.linkedin.com/in/%C3%A9rika-henrichs-ribeiro-da-cruz-7a97a9344)
* GitHub: https://github.com/ErikaCruz96
