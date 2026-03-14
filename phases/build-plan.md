\# Build Plan — SOC Homelab v2



\## Build Order



| Step | Phase | Description | Depends On |

|------|-------|-------------|------------|

| 1 | Phase 0 | Define scope, structure, design docs | Nothing |

| 2 | Phase 1 | Fresh Proxmox install, storage setup, bridges | Phase 0 |

| 3 | Phase 2 | OPNsense firewall (FW-01) | Phase 1 |

| 4 | Phase 3 | SOC tools: Wazuh, Velociraptor, BookStack | Phase 2 |

| 5 | Phase 4 | DC-01: AD DS + DNS, domain users, GPO | Phase 2 |

| 6 | Phase 5 | WS-01 + WS-02: domain join, Sysmon, logging | Phase 4 |

| 7 | Phase 6 | Telemetry: agents enrolled, logs validated | Phase 3 + 5 |

| 8 | Phase 7 | 5 detection scenarios executed | Phase 6 |

| 9 | Phase 8 | Investigation workflow per scenario | Phase 7 |

| 10 | Phase 9 | Runbooks + case reports in BookStack | Phase 8 |

| 11 | Phase 10 | Portfolio packaging + interview prep | Phase 9 |



\## Rule: Each Phase Must End With



1\. \*\*Verify\*\* — Prove it works (ping test, log check, service status)

2\. \*\*Document\*\* — Update the relevant files the same day

3\. \*\*Explain\*\* — Write down what you would say if asked about it in an interview



\## What "Done" Looks Like



See README.md → Success Criteria for the complete checklist.



\## Estimated Timeline



This is a side project. No rush. But having a target prevents drift:



| Phase | Estimated Effort |

|-------|-----------------|

| Phase 0 | 1 session (today) |

| Phase 1 | 1–2 sessions |

| Phase 2 | 1 session |

| Phase 3 | 2–3 sessions |

| Phase 4 | 1–2 sessions |

| Phase 5 | 1–2 sessions |

| Phase 6 | 1–2 sessions |

| Phase 7–8 | 3–5 sessions |

| Phase 9–10 | 2–3 sessions |

| \*\*Total\*\* | \*\*\~15–20 sessions\*\* |



