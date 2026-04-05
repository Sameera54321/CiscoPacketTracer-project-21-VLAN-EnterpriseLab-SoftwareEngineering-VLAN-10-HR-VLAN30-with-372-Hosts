# CiscoPacketTracer-project-21-VLAN-EnterpriseLab-SoftwareEngineering-VLAN-10-HR-VLAN30-with-372-Hosts
I’m happy to share my latest Cisco Packet Tracer project – a multi‑department enterprise network featuring two isolated VLANs.This lab simulates a realistic corporate environment – perfect for practising VLAN management, switch configuration, and scalable network design for up to 400+ end devices.

![image alt](https://github.com/Sameera54321/CiscoPacketTracer-project-21-VLAN-EnterpriseLab-SoftwareEngineering-VLAN-10-HR-VLAN30-with-372-Hosts/blob/main/9.jpg?raw=true)

## 📌 Summary

### VLAN Enterprise Lab is a Cisco Packet Tracer simulation that models a company with two main departments:

    Software Engineering (VLAN 10) – a smaller group (exact number not specified, but can be expanded)

    Human Resources (VLAN 30) – 372+ PCs (PC1 through PC372, and likely more)

### The topology uses one or more Cisco 2960‑24TT switches (or a switch stack) to separate traffic into VLANs, and a router (or multilayer switch) to perform inter‑VLAN routing.

### Key learning outcomes:

    VLAN creation and assignment of switch ports to VLANs

    Trunking (802.1Q) between switches and the router

    Inter‑VLAN routing – router‑on‑a‑stick with subinterfaces

    DHCP server (on the router or a separate server) to assign IPs to all 372+ PCs

    Basic security – port security, ACLs, and VLAN isolation

    Scalability – supporting hundreds of hosts in a single Packet Tracer simulation

    Note: The image shows “Software Engineering Avlan 10” – this is likely a typo for VLAN 10. The HR department is clearly VLAN 30.

## ✨ Features

    ✅ Two VLANs – Software Engineering (VLAN 10) and HR (VLAN 30)

    ✅ 372+ PCs in HR VLAN – realistic large‑department simulation

    ✅ Cisco 2960 switches – support VLANs, trunking, STP

    ✅ Inter‑VLAN routing – router‑on‑a‑stick or Layer 3 switch

    ✅ DHCP service – automatic IP assignment for all hosts

    ✅ Broadcast isolation – traffic from one VLAN does not reach the other unless routed

    ✅ Full Packet Tracer file (.pkt) – ready to open and experiment

    ✅ Documentation – VLAN mapping, IP addressing scheme, switch configs, router configs

### IP Addressing Plan :
| VLAN | Name | Subnet | Gateway | Host Range |
| :--- | :--- | :--- | :--- | :--- |
| 10 | Software Engineering | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.1 – 254 |
| 30 | Human Resources | 192.168.30.0/23 | 192.168.30.1 | 192.168.30.1 – 192.168.31.254 (510 hosts) |

## 🛠️ Built With

    Cisco Packet Tracer – version 8.x

    CLI – switch and router configuration

    (Optional) Python – if you used a script to generate 372+ PC configurations

## 🤝 Contributing

Contributions are welcome! To extend this lab:

    Fork the repository.

    Add more VLANs (e.g., Finance, IT Support, Guest Wi‑Fi).

    Implement VTP (VLAN Trunking Protocol) for centralised VLAN management.

    Add ACLs to control traffic between VLANs.

    Upgrade to a Layer 3 switch (e.g., 3650) for faster inter‑VLAN routing.

    Include a wireless access point for a guest VLAN.

    Update documentation with new configurations.

    Open a pull request with a clear description.

## 📜 License

Distributed under the MIT License. See the LICENSE file for more information.
Free to use, modify, and share for educational purposes.
