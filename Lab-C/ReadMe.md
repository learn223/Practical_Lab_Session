# Lab C: Defensive Configuration Review

**Objective:** Audit the baseline security posture of an authorized lab host without modifying production settings, identify key risks, and prioritize remediation actions.

## Scope & Environment

- **Target Host:** `Lab Laptop - Windows 10`
- **Review Date:** `2nd Decemeber 2026`
- **Scope Note:** Non-intrusive, read-only inspection only. No system settings were altered during this review.

---

## 1. Configuration Observations

| Audit Area                        | Command / Check Used                       | Current State (Observed)                          | Baseline / Expected State                  |
| :-------------------------------- | :----------------------------------------- | :------------------------------------------------ | :----------------------------------------- |
| **Host Firewall**                 | `netsh advfirewall show allprofiles state` | `ON for Domain, Private, and Public`              | Enabled on all active profiles             |
| **OS & App Updates**              | `wmic qfe list brief`                      | `Last updated on 11/21/2026; no updates pending]` | Up to date with auto-updates enabled       |
| **Screen Lock & Password Policy** | `net accounts`                             | `Min length: 0; Screen timeout: 10 mins`          | Auto-lock ≤ 5 mins; strong password policy |
| **Unnecessary Services / Apps**   | `Get-Service`                              | `Found no unused service/app running`             | Only required ervices/apps active          |
| **Least Privilege**               | `net localgroup Administrators`            | `Daily user account has Administrator rights`     | Daily use on a Standard User account       |

---

## 2. Identified Risks

- **[High Risk] Excessive Account Privileges:** `Using an Administrator account for daily tasks means malware or a compromised app immediately gains full control over the system.`
- **[High Risk] Missing Security Patches:** `Pending or disabling of automatic OS updates leave known vulnerabilities exposed to exploitation.`
- **[Medium Risk] Weak Lockout / Idle Timeout:** `A long screen-lock timeout allows unauthorized physical access if the device is left unattended.`
- **[Low/Medium Risk] Firewall Configuration Gaps:** `Any disabled profile or overly permissive inbound rule exposes local services on untrusted networks.`

---

## 3. Prioritized Recommendations (Ranked by Urgency)

1. **[Urgency 1 - Immediate] Enforce Least Privilege:** Create a separate Standard User account for daily work and restrict the Administrator account strictly to system maintenance.
2. **[Urgency 2 - Immediate] Apply Pending OS & Software Updates:** Install all pending security patches and confirm automatic updates are turned on.
3. **[Urgency 3 - High] Verify & Harden Host Firewall:** Ensure the firewall remains enabled across all profiles (especially Public) with inbound connections blocked by default.
4. **[Urgency 4 - Medium] Tighten Screen Lock & Password Policy:** Set the idle screen lock to **5 minutes or less** and enforce a strong password/passphrase minimum length.
