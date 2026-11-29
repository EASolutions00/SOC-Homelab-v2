# Build Plan — SOC Homelab v2

## Build Order

| Step | Phase | Description | Depends On | Status |
|------|-------|-------------|------------|--------|
| 1 | Phase 0 | Define scope, structure, design docs | Nothing | ✅ Complete |
| 2 | Phase 1 | Fresh Proxmox install, storage setup, bridges | Phase 0 | ✅ Complete |
| 3 | Phase 2 | OPNsense firewall (FW-01) | Phase 1 | ✅ Complete |
| 4 | Phase 3 | SOC tools: Wazuh, Velociraptor, BookStack | Phase 2 | ✅ Complete |
| 5 | Phase 4 | DC-01: AD DS + DNS, domain users, GPO | Phase 2 | ✅ Complete |
| 6 | Phase 5 | WS-01 + WS-02: domain join, Sysmon, logging | Phase 4 | ✅ Complete |
| 7 | Phase 6 | Telemetry: agents enrolled, logs validated | Phase 3 + 5 | ✅ Complete |
| 8 | Phase 7 | 5 detection scenarios executed | Phase 6 | 🔄 In progress (1 of 5) |
| 9 | Phase 8 | Investigation workflow per scenario | Phase 7 | 🔄 Started (Scenario 01) |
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
| Phase 5 | 1–2 sessions | 2 sessions ✅ |
| Phase 6 | 1–2 sessions | — |
| Phase 7–8 | 3–5 sessions | — |
| Phase 9–10 | 2–3 sessions | — |
| **Total** | **~15–20 sessions** | **12 sessions so far** |

## Git Commit History

| Commit | Message | Phase |
|--------|---------|-------|
| df69321 | Phase 0: project structure, design docs, scope, and success criteria defined | Phase 0 |
| d7a513e | minor modification for readability of files | Docs |
| 0feebe0 | Phase 1 Step 1: Fresh Proxmox install verified, added isos/ to gitignore | Phase 1 |
| 27e67cd | Phase 1 Step 2: HDD wiped, formatted ext4, mounted, fstab tested, registered as Proxmox storage | Phase 1 |
| fd4d00d | Phase 1 Steps 3-5: vmbr1 created, repos configured, system updated, Phase 1 verified complete | Phase 1 |
| a51ab10 | Phase 2-3: OPNsense configured, Wazuh/Velociraptor/BookStack installed, all ports verified | Phase 2-3 |
| 8655024 | Delete phases/build-plan.md | Docs |
| 54be74d | Phase 2-4: OPNsense, SOC tools, AD seeding verified, SSD swap completed, all docs updated | Phase 2-4 |
| 1cac27b | Fix: Updated git commit history in build-plan | Docs |
| 99a57b6 | Update docs through Phase 6 completion | Phase 5-6 |
| 1d053e1 | Update docs through Phase 6 completion | Phase 5-6 |
| 61f8a78 | Delete docs directory | Repo layout |
| 456245c | Reorganize repo: separate infrastructure build from detection lab | Repo layout |
| 05b22cf | Merge branch 'main' of https://github.com/EASolutions00/SOC-Homelab-v2 | Merge |
| 880b36d | Move all build documentation into /infrastructure/ subfolder | Repo layout |
| 0f0dc52 | Complete Phase 6 documentation updates + scaffold detection-lab | Phase 7 (scaffold) |
| aeb8adb | Fix 10 issues across README, lab-inventory, phase-5-summary | Docs |
| b93f65c | Mark ATK-01 built, fix the RAM total, add the Scenario 01 report | Phase 7 |
| 89dedab | Fill in the report author; remove pasted script lines from .gitignore | Docs |
| d3a67ac | Phase status: Phase 7 in progress (1 of 5), ATK-01 active, rules 100020-21 | Docs |

Listed up to `d3a67ac` (2026-11-30). A commit cannot list its own hash, so the newest commit is always missing here; `git log` shows every commit.
