# SOC Homelab — Incident Case Report
## Scenario 01: Brute-Force Logon Attack & Account Lockout

---

### 1. Summary

On March 30, 2026, the Wazuh SIEM generated a Level 10 alert
(Rule 100020) indicating a brute-force logon attack targeting
the domain account `alice.user` in the `corp.lab` Active Directory
environment. The attack originated from workstation WS-01
(10.10.10.10) and targeted domain controller DC-01 (10.10.10.5).
The attack resulted in the account being locked out after 5
failed attempts, as detected by Wazuh Rule 100021.

Investigation using Velociraptor endpoint forensics confirmed
185 failed logon events (Event ID 4625) and 3 account lockout
events (Event ID 4740) on DC-01. The attack used NTLM
authentication over SMB (Logon Type 3) with sequential
incorrect passwords.

**Severity:** High (Level 10)
**MITRE ATT&CK:** T1110.001 — Brute Force: Password Guessing
**Status:** Contained (account locked out by Group Policy)

---

### 2. Detection

| Field             | Value                                    |
|-------------------|------------------------------------------|
| Alert Source      | Wazuh SIEM (SOC-01 / 192.168.58.60)     |
| Custom Rule       | 100020 (brute-force correlation)         |
| Rule Level        | 10 (High)                                |
| Built-in Rule     | 60122 (individual failed logon)          |
| Detection Time    | 2026-03-30T17:01:36Z                     |
| Agent             | DC-01 (Agent ID: 003)                    |
| Decoder           | windows_eventchannel                     |

#### How the Detection Works:

- **Rule 60122** (built-in, Level 5) fires for each individual
  Windows Event 4625 (failed logon)
- **Rule 100020** (custom, Level 10) fires when rule 60122
  triggers 5+ times within a 120-second window, indicating
  a brute-force pattern rather than a single typo
- **Rule 100021** (custom, Level 10) fires when Windows Event
  4740 (account lockout) occurs, escalating the built-in
  rule 60115 (Level 9) and adding MITRE ATT&CK context

---

### 3. Affected Assets

| Asset   | Role              | IP Address   | Involvement          |
|---------|-------------------|--------------|----------------------|
| DC-01   | Domain Controller | 10.10.10.5   | Target (auth server) |
| WS-01   | Workstation       | 10.10.10.10  | Attack source        |
| alice.user | Domain Account | N/A         | Targeted account     |

---

### 4. Attack Timeline

| Time (UTC)              | Event ID | Description                          |
|-------------------------|----------|--------------------------------------|
| 2026-03-30T17:01:28Z    | 4625     | First failed logon — alice.user      |
| 2026-03-30T17:01:34Z    | 4625     | Continued failed attempts            |
| ~2026-03-30T17:01:38Z   | 4625     | 5th failure — lockout threshold hit  |
| ~2026-03-30T17:01:38Z   | 4740     | Account lockout triggered            |
| 2026-03-30T17:01:42–54Z | 4625     | Additional failures (post-lockout)   |

*Timestamps from DC-01 Security Event Log via Velociraptor*

---

### 5. Technical Analysis

#### 5.1 Attack Method

The attacker used **NTLM authentication over SMB** (Logon Type 3)
to attempt network logons against the `alice.user` domain account.
Each attempt used a different incorrect password, consistent with
a password guessing attack (MITRE T1110.001).

Key indicators from Event 4625:
- **Status:** 0xC000006D (logon failure)
- **Sub Status:** 0xC000006A (bad password — not "user not found")
- **Authentication Package:** NTLM
- **Logon Process:** NtLmSsp
- **Workstation Name:** WS-01

The Sub Status `0xC000006A` is significant because it confirms
the account EXISTS but the password was wrong. A "user not found"
would show `0xC0000064` instead. This tells us the attacker
already knew valid usernames — possible prior reconnaissance.

#### 5.2 Account Lockout

The domain's Account Lockout Policy (configured via Default
Domain Policy GPO) locked the account after 5 failed attempts:

| Policy Setting                     | Value       |
|------------------------------------|-------------|
| Account lockout threshold          | 5 attempts  |
| Account lockout duration           | 15 minutes  |
| Reset lockout counter after        | 15 minutes  |

The lockout effectively **contained** the attack — further
authentication attempts were rejected regardless of password.

#### 5.3 Why Event 4740 Doesn't Contain Source IP

Event 4740 records the **Caller Computer Name** (WS-01) but
NOT the source IP address. To determine the attacker's IP,
the analyst must correlate backwards from the 4740 timestamp
to the preceding cluster of 4625 events, which DO contain
the source IP (10.10.10.10). This cross-event correlation
is a standard SOC investigation technique.

---

### 6. Evidence Collected

#### 6.1 Wazuh SIEM Alerts

| Rule ID | Description                        | Hits | Level |
|---------|------------------------------------|------|-------|
| 60122   | Logon Failure - bad password       | 4+   | 5     |
| 100020  | Brute-force: 5+ failures in 2 min | 2    | 10    |
| 60115   | Account locked out                 | 1    | 9     |
| 100021  | Account lockout escalated          | 1    | 10    |

#### 6.2 Velociraptor Forensic Collections

| Artifact                           | Target | Results               |
|------------------------------------|--------|-----------------------|
| Windows.EventLogs.EvtxHunter       | DC-01  | 185x 4625, 3x 4740   |
| Windows.EventLogs.EvtxHunter       | WS-01  | 107x 4648             |
| Windows.System.Pslist              | WS-01  | Process snapshot      |

#### 6.3 Manual Verification (DC-01 PowerShell)

- `Get-WinEvent` confirmed 13 Event 4625 entries for alice.user
- `Get-WinEvent` confirmed 1 Event 4740 entry
- `net user alice.user /domain` confirmed account lockout state

---

### 7. MITRE ATT&CK Mapping

| Tactic          | Technique                        | ID        | Evidence                     |
|-----------------|----------------------------------|-----------|------------------------------|
| Credential Access | Brute Force: Password Guessing | T1110.001 | 185x Event 4625 from same IP |

---

### 8. Recommendations

1. **Monitor for repeated lockouts** — If alice.user gets
   locked out again after unlock, the attacker may still
   be active
2. **Investigate WS-01** — Determine if WS-01 is compromised
   or if a legitimate user ran the attack tool
3. **Password reset** — Reset alice.user's password before
   unlocking the account
4. **Network segmentation** — Consider limiting which
   workstations can authenticate to the domain controller
5. **Implement MFA** — Multi-factor authentication would
   prevent password-only brute force attacks

---

### 9. Lessons Learned (Lab Reflection)

#### What Worked:
- Custom Wazuh rule 100020 successfully correlated multiple
  Level 5 events into a single Level 10 alert
- The Account Lockout Policy contained the attack automatically
- Velociraptor provided forensic evidence beyond what the
  SIEM captured

#### What Required Adjustment:
- Rule 100021 initially referenced the wrong parent rule
  (60137 instead of 60115) — discovered during testing and
  fixed. This highlights the importance of validating which
  built-in rules actually fire in YOUR environment
- The Velociraptor date filter used local time instead of
  UTC, returning zero results initially — fixed by removing
  date filters

#### Skills Demonstrated:
- SIEM alert triage and investigation
- Custom detection rule creation (frequency-based correlation)
- Endpoint forensic evidence collection
- Cross-tool correlation (Wazuh → Velociraptor)
- MITRE ATT&CK framework mapping
- Windows Security Event Log analysis
- Active Directory security (lockout policy configuration)

---

**Report prepared by:** Elijah Amorsolo
**Date:** March 31, 2026
**Classification:** Lab Exercise — Scenario 01 of 05
