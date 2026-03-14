\# Network Topology — SOC Homelab v2



\## Diagram



&#x20;               ┌──────────────┐

&#x20;               │  HOME ROUTER │

&#x20;               │ 192.168.58.1 │

&#x20;               └──────┬───────┘

&#x20;                      │

&#x20;               ┌──────┴───────────────────────────────────┐

&#x20;               │              vmbr0 — HOME LAN            │

&#x20;               │            192.168.58.0/24                │

&#x20;               └──┬────────┬────────┬────────┬────────┬───┘

&#x20;                  │        │        │        │        │

&#x20;             ┌────┴───┐┌───┴──┐┌───┴──┐┌───┴──┐┌───┴────┐

&#x20;             │PROXMOX ││ SOC  ││  IR  ││ DOC  ││  FW-01 │

&#x20;             │PVE-01  ││  01  ││  01  ││  01  ││  WAN   │

&#x20;             │  .29   ││ .60  ││ .61  ││ .62  ││  DHCP  │

&#x20;             └────────┘└──────┘└──────┘└──────┘└───┬────┘

&#x20;                                                   │

&#x20;               ┌───────────────────────────────────┴───┐

&#x20;               │            vmbr1 — LAB LAN            │

&#x20;               │           10.10.10.0/24               │

&#x20;               └──┬────────┬────────┬────────┬────────┘

&#x20;                  │        │        │        │

&#x20;             ┌────┴───┐┌───┴──┐┌───┴──┐┌───┴────┐

&#x20;             │  DC-01 ││WS-01 ││WS-02 ││ ATK-01 │

&#x20;             │   .5   ││ .10  ││ .11  ││  .99   │

&#x20;             └────────┘└──────┘└──────┘└────────┘



\## Key Design Decisions



\### Why OPNsense sits between the two networks

\- The Home LAN is where your management tools live (Wazuh, Velociraptor, BookStack)

\- The Lab LAN is where your "enterprise" lives (AD, workstations, attacker)

\- OPNsense performs NAT so Lab LAN can reach out (for Wazuh agents, internet)

\- But Home LAN cannot directly reach in (realistic segmentation)



\### Why infra VMs are on the Home LAN, not the Lab LAN

\- You need reliable browser/SSH access from your main PC

\- Wazuh and Velociraptor are management tools, not enterprise assets

\- Placing them on the Home LAN avoids routing complexity for management access

\- In a real enterprise, the SIEM would be on a management VLAN — this is the equivalent



\### Why only two networks

\- Two networks demonstrate real segmentation and NAT

\- Additional VLANs would add router configuration complexity without improving detection skills

\- This topology is easy to explain in an interview in under 60 seconds



