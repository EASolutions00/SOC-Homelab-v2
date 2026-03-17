# Build Plan — SOC Homelab v2

## Build Order

| Step | Phase | Description | Depends On | Status |
|------|-------|-------------|------------|--------|
| 1 | Phase 0 | Define scope, structure, design docs | Nothing | ✅ Complete |
| 2 | Phase 1 | Fresh Proxmox install, storage setup, bridges | Phase 0 | ✅ Complete |
| 3 | Phase 2 | OPNsense firewall (FW-01) | Phase 1 | ✅ Complete |
| 4 | Phase 3 | SOC tools: Wazuh, Velociraptor, BookStack | Phase 2 | ✅ Complete |
| 5 | Phase 4 | DC-01: AD DS + DNS, domain users, GPO | Phase 2 | ✅ Complete |
| 6 | Phase 5 | WS-01 + WS-02: domain join, Sysmon, logging | Phase 4 | 🔋 Next |
| 7 | Phase 6 | Telemetry: agents enrolled, logs validated | Phase 3 + 5 | 📋 Planned |
| 8 | Phase 7 | 5 detection scenarios executed | Phase 6 | 📋 Planned |
| 9 | Phase 8 | Investigation workflow per scenario | Phase 7 | 📋 Planned |
| 10 | Phase 9 | Runbooks + case reports in BookStack | Phase 8 | 📋 Planned |
| 11 | Phase 10 | Portfolio packaging + interview prep | Phase 9 | 📋 Planned |

## Rule: Each Phase Must End With

1. **Verify** — Prove it works (ping test, log check, service status)
2. **Document** — Update the relevant files the same day
3. **Explain** — Write down what you would say if asked about it in an interview

## What "Done" Looks Like

See README.md → Success Criteria for the complete checklist.

## Estimated Timeline

This is a side project. No rush. But having a target prevents drift:

| Phase | Estimated Effort | Actual |
|-------|-----------------|--------|
| Phase 0 | 1 session | 1 session ✅ |
| Phase 1 | 1–2 sessions | 2 sessions ✅ |
| Phase 2 | 1 session | 1 session ✅ |
| Phase 3 | 2–3 sessions | 3 sessions ✅ |
| Phase 4 | 1–2 sessions | 3 sessions ✅ |
| Phase 5 | 1–2 sessions | — |
| Phase 6 | 1–2 sessions | — |
| Phase 7–8 | 3–5 sessions | — |
| Phase 9–10 | 2–3 sessions | — |
| **Total** | **~15–20 sessions** | **10 sessions so far** |

## Git Commit History

| Commit | Message | Phase |
|--------|---------|-------|
| Initial | Phase 0: Initial project structure, design docs, IP plan, scope defined | Phase 0 |
| 0feebe0 | Phase 1 Step 1: Fresh Proxmox install verified, added isos/ to gitignore | Phase 1 |
| 27e67cd | Phase 1 Step 2: HDD wiped, formatted ext4, mounted, fstab tested, registered as Proxmox storage | Phase 1 |
| fd4d00d | Phase 1 Steps 3-5: vmbr1 created, repos configured, system updated, Phase 1 verified complete | Phase 1 |
| Pending | Phase 2-3: OPNsense configured, Wazuh/Velociraptor/BookStack installed, all ports verified | Phase 2-3 |
| Pending | Phase 4: AD seeding verified, SSD swap, IR-01 migrated to NVMe | Phase 4 |
