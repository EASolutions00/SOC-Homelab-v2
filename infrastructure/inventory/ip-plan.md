# IP Plan — SOC Homelab v2

## Networks

| Network | Subnet | CIDR | Bridge | Gateway | Purpose |
|---------|--------|------|--------|---------|---------|
| Home LAN | 192.168.58.0 | /24 | vmbr0 | 192.168.58.1 (home router) | Infrastructure management |
| Lab LAN | 10.10.10.0 | /24 | vmbr1 | 10.10.10.1 (OPNsense LAN) | Isolated enterprise segment |

## Why Only Two Networks

In v1, four additional networks were planned (MGMT, CORP, SERVER, ATTACK) but none were implemented.
In v2, we use exactly two networks because:

1. Two networks are enough to demonstrate segmentation
2. Additional VLANs add complexity without adding detection value at this stage
3. This matches what you can explain clearly in an interview
4. OPNsense still provides real NAT, routing, and firewall functionality between the two

## Home LAN Assignments (192.168.58.0/24)

| IP | Host | Role | Status |
|----|------|------|--------|
| 192.168.58.1 | Home Router | Gateway, DNS upstream | Active |
| 192.168.58.29 | PVE-01 | Proxmox hypervisor | Active |
| 192.168.58.60 | SOC-01 | Wazuh SIEM | Active |
| 192.168.58.61 | IR-01 | Velociraptor DFIR | Active |
| 192.168.58.62 | DOC-01 | BookStack | Active |
| 192.168.58.123 | FW-01 WAN | OPNsense WAN interface (DHCP — may change) | Active |

## Lab LAN Assignments (10.10.10.0/24)

| IP | Host | Role | Status |
|----|------|------|--------|
| 10.10.10.1 | FW-01 LAN | OPNsense LAN gateway | Active |
| 10.10.10.5 | DC-01 | Domain Controller | Active |
| 10.10.10.10 | WS-01 | Domain workstation | Active |
| 10.10.10.11 | WS-02 | Domain workstation | Active |
| 10.10.10.99 | ATK-01 | Attacker | Active |
| 10.10.10.100–200 | DHCP range | Dynamic clients (managed by OPNsense) | Active |

## Traffic Flow Rules

| From | To | Path | Status |
|------|----|------|--------|
| Lab LAN → Internet | Via OPNsense NAT | Verified (ping 8.8.8.8 from FW-01) |
| Lab LAN → Home LAN infra | Via OPNsense NAT | Route works (NAT verified; used by the Wazuh agents and Velociraptor clients on DC-01, WS-01 and WS-02 since Phase 6) |
| Home LAN → Lab LAN | No route (by design) | Blocked unless port forward configured |
| Main PC → Infra VMs | Direct on Home LAN | Verified (SSH, HTTPS) |
| Main PC → Lab LAN VMs | Not direct | Use RDP through OPNsense port forward, or access from LAN-side VM |
| Main PC → OPNsense GUI | Not direct | Use pfctl -d workaround, or access from LAN-side VM |

## DNS Plan

| Network | DNS Server | Notes |
|---------|------------|-------|
| Home LAN | 192.168.58.1 (home router) | Default for all infra VMs |
| Lab LAN | 10.10.10.5 (DC-01) | After AD is deployed; DC-01 is authoritative for corp.lab |
| Lab LAN fallback | 10.10.10.1 (OPNsense Unbound) | Before AD exists, or if DC-01 is down |

## OPNsense DNS Configuration

| Setting | Value |
|---------|-------|
| Unbound DNS Resolver | Enabled |
| DNSSEC Support | Enabled |
| Harden DNSSEC data | Disabled (causes failures on unsigned domains) |
| Upstream DNS | 8.8.8.8, 8.8.4.4 |
| Override DNS via DHCP | Enabled |
| Automatic DHCP/DNS registration | Enabled |
