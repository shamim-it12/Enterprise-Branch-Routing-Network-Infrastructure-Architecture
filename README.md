# Enterprise Branch Routing & Network Infrastructure Architecture

## Project Overview
This project documents a MikroTik-based enterprise branch network setup designed to provide centralized LAN connectivity, automatic IP configuration, flexible WAN connectivity, and secure internet access.

## Key Features
- **LAN Bridge:** Consolidates LAN ports into a single bridge interface for simplified traffic management.
- **DHCP & DNS:** Distributes IP addresses and DNS settings automatically to client devices.
- **Flexible WAN Support:** Designed to work with PPPoE, Static IP, or Dynamic DHCP Client WAN connections.
- **NAT Masquerade:** Uses firewall masquerading to allow private LAN devices to access the public internet through the WAN interface.
- **Monitoring & Troubleshooting:** Supports real-time logging and interface monitoring through MikroTik WinBox.

## Network Architecture
The intended traffic flow is:

`LAN Clients → MikroTik Bridge → Router Firewall/NAT → WAN → Internet`

## Technologies & Tools
- MikroTik RouterOS
- MikroTik WinBox
- DHCP Server
- DNS
- Firewall NAT (Masquerade)
- PPPoE / Static IP / DHCP Client (WAN options)

## Repository Contents
- `README.md` — project overview, features, and architecture.
- `docs/` — add your network topology diagram and implementation notes here.
- `configs/` — add your actual, sanitized MikroTik RouterOS export here.

## Important Configuration Note
This repository is a project documentation starter. It does not contain a verified RouterOS configuration export. Add your own configuration from the lab/router before presenting it as a completed implementation.

Before publishing a RouterOS export, remove or replace passwords, usernames, public IP addresses, VPN keys, certificates, serial numbers, and other private information.

## Learning Outcomes
- Understanding bridge-based LAN design.
- Configuring DHCP and DNS services for client devices.
- Understanding common WAN connection methods.
- Applying source NAT masquerading for internet access.
- Monitoring interfaces and logs for troubleshooting.
