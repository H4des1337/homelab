# pfSense Firewall Setup

## Environment
- Hypervisor: Proxmox VE
- VM: pfSense CE 2.8.1
- CPU: 1 core
- RAM: 1 GB
- Disk: 10 GB

## Network Interfaces
- WAN: vmbr0 (DHCP, 192.168.1.0/24)
- LAN: vmbr1 (192.168.100.0/24)

## Purpose
Acts as the perimeter firewall for the homelab, providing
network segmentation, NAT, and traffic inspection.
