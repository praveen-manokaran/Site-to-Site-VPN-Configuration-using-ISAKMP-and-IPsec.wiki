Site-to-Site VPN Configuration using ISAKMP and IPsec

Objective:
To simulate a secure site-to-site VPN tunnel between two branch offices using Cisco routers in Packet Tracer, demonstrating encrypted communication and ACL-based traffic filtering.

Outcome:
✔ Secure IPsec VPN tunnel established between Router A (192.168.10.0/24) and Router B (192.168.20.0/24).
✔ ACL used to define interesting traffic for VPN.
✔ Transform set and crypto map configured for IPsec encryption.
✔ Tunnel verified with ICMP (ping) across branches.
✔ Project showcases real-world VPN concepts in a lab environment.

Tools Used:
- Cisco Packet Tracer

Steps Performed:
1. Configured IP addressing on LAN and WAN interfaces of both routers.
2. Defined ISAKMP policy and IPsec transform set.
3. Created ACL for interesting traffic and applied crypto map.
4. Applied crypto map on WAN interfaces.
5. Verified tunnel establishment and secure data transfer.

Topics Covered:
- VPN (IPSec)
- ISAKMP Phase 1
- Crypto ACLs
- Transform Sets
- Site-to-Site Tunnel
- Basic Network Security

Overview:
This project demonstrates how to securely connect two remote branches over an untrusted network using IPsec site-to-site VPN. It's a hands-on simulation of enterprise-level VPN deployment, suitable for portfolio and skill validation.
