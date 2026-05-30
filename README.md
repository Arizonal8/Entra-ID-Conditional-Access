# Microsoft Entra ID — Conditional Access Lab

> **SC-300 Identity and Access Administrator** | Hands-on lab demonstrating the full Conditional Access policy lifecycle in Microsoft Entra ID.

---

## Project Overview

This lab implements a production-grade Conditional Access (CA) policy in a Microsoft Entra ID tenant (ArizayLab). The policy enforces Multi-Factor Authentication and device compliance for all users signing in from outside a trusted corporate IP range, while preserving emergency access via a break-glass account exclusion.

The project covers every step tested on the **SC-300 Microsoft Identity and Access Administrator** certification exam, including policy creation, pilot group assignment, named location configuration, report-only evaluation, live enforcement, and break-glass account protection.

---

## Architecture

```
ArizayLab Tenant (Entra ID P2)
│
├── CA-Pilot-Users (Security Group)
│   ├── test.user1@ArizayLab.onmicrosoft.com
│   └── testuser2@ArizayLab.onmicrosoft.com
│
├── Conditional Access Policy: "Require MFA and Compliant Device"
│   ├── Assignments  → CA-Pilot-Users group
│   ├── Conditions   → Any location EXCEPT Corporate Office (trusted)
│   ├── Cloud apps   → All cloud apps
│   ├── Grant        → Require MFA + Compliant/Entra joined device
│   └── Exclusion    → ArinzeIhekweme (break-glass account)
│
├── Named Location: Corporate Office
│   └── IP Range: 5.151.212.210/32 (marked as trusted)
│
└── Sign-in Logs → exported to /logs
```

---

## What Was Built

| Component | Detail |
|---|---|
| Tenant | ArizayLab.onmicrosoft.com |
| Licence | Microsoft Entra ID P2 |
| Policy name | Require MFA and Compliant Device |
| Pilot group | CA-Pilot-Users (2 members) |
| Trusted location | Corporate Office — 5.151.212.210/32 |
| Grant controls | MFA + compliant or Entra-joined device |
| Break-glass account | ArinzeIhekweme@ArizayLab.onmicrosoft.com |
| Policy state tested | Report-only → On |

---

## Policy Test Results

### test.user1

| Scenario | Connection | Result |
|---|---|---|
| Tor Browser (Azure Portal) | Tor exit node | ❌ Blocked |
| VPN Browser (Opera + VPN) | VPN IP — Sweden | ❌ Blocked |
| Office WiFi | Trusted IP | ✅ Allowed |
| Mobile Hotspot | Normal ISP | ✅ Allowed |
| Tor (myaccount.microsoft.com) | Tor exit node | ✅ Allowed* |

### testuser2

| Scenario | Connection | Result |
|---|---|---|
| Tor Browser (Azure Portal) | Tor exit node | ❌ Blocked |
| VPN Browser (Opera + VPN) | VPN IP — Sweden | ❌ Blocked |
| Office WiFi | Trusted IP | ✅ Allowed |
| Ubuntu VM | Normal ISP | ✅ Allowed |
| VPN (myaccount.microsoft.com) | VPN IP | ✅ Allowed* |

> \* `myaccount.microsoft.com` uses a separate access policy that does not require device compliance. This is expected Microsoft behaviour. To restrict it, add it explicitly to the cloud apps scope.

---

## Evidence

### Admin Configuration

| File | Description |
|---|---|
| ![Pilot group](evidence/admin/01-ca-pilot-users-group-overview.png) | CA-Pilot-Users group with 2 members assigned |
| ![Policy](evidence/admin/02-conditional-access-policy-report-only.png) | Conditional Access policy in report-only state |
| ![Named location](evidence/admin/03-named-location-corporate-office-config.png) | Corporate Office named location with trusted IP |
| ![Entra overview](evidence/admin/04-entra-id-global-admin-overview.png) | Entra ID tenant — Global Admin account |
| ![Break-glass](evidence/admin/05-break-glass-account-access-validated.png) | Break-glass account successfully bypassing policy |
| ![VPN IP](evidence/admin/06-vpn-ip-verification-whatismyip.png) | VPN IP verification (Hern Labs AB — Sweden) |

### test.user1 Evidence

| File | Description |
|---|---|
| ![Blocked Tor](evidence/testuser1/01-testuser1-blocked-tor-browser.png) | Blocked — Tor browser (Azure Portal) |
| ![Blocked VPN](evidence/testuser1/02-testuser1-blocked-vpn-opera.png) | Blocked — VPN via Opera browser |
| ![Allowed WiFi](evidence/testuser1/03-testuser1-allowed-office-wifi.png) | Allowed — Office WiFi (trusted location) |
| ![Allowed Tor myaccount](evidence/testuser1/04-testuser1-allowed-tor-myaccount.png) | Allowed — myaccount.microsoft.com via Tor |
| ![Allowed Hotspot](evidence/testuser1/05-testuser1-allowed-mobile-hotspot.png) | Allowed — Mobile hotspot (normal ISP) |

### testuser2 Evidence

| File | Description |
|---|---|
| ![Blocked Tor](evidence/testuser2/01-testuser2-blocked-tor-browser.png) | Blocked — Tor browser (Azure Portal) |
| ![Blocked VPN](evidence/testuser2/02-testuser2-blocked-vpn-opera.png) | Blocked — VPN via Opera browser |
| ![Allowed WiFi](evidence/testuser2/03-testuser2-allowed-office-wifi.png) | Allowed — Office WiFi (trusted location) |
| ![Allowed VM](evidence/testuser2/04-testuser2-allowed-ubuntu-vm.png) | Allowed — Ubuntu VM (VMware Workstation) |
| ![Allowed VPN myaccount](evidence/testuser2/05-testuser2-allowed-vpn-myaccount.png) | Allowed — myaccount.microsoft.com via VPN |

---

## Sign-in Logs

Exported from Entra ID → Monitoring → Sign-in logs.

| File | Contents |
|---|---|
| `logs/testuser1-sign-in-logs.csv` | Full sign-in history for test.user1 |
| `logs/testuser2-sign-in-logs.csv` | Full sign-in history for testuser2 |
| `logs/interactive-sign-ins-with-failures.csv` | All interactive sign-ins including failures |
| `logs/interactive-sign-ins-report-only-policy.csv` | Sign-ins captured during report-only phase |
| `logs/interactive-sign-ins-2026-05-29-to-30.csv` | Full 24-hour sign-in export |

---

## Folder Structure

```
entra-conditional-access-lab/
├── README.md
├── GITHUB_DESCRIPTION.txt
├── docs/
│   └── how-to-guide.txt
├── evidence/
│   ├── admin/
│   │   ├── 01-ca-pilot-users-group-overview.png
│   │   ├── 02-conditional-access-policy-report-only.png
│   │   ├── 03-named-location-corporate-office-config.png
│   │   ├── 04-entra-id-global-admin-overview.png
│   │   ├── 05-break-glass-account-access-validated.png
│   │   └── 06-vpn-ip-verification-whatismyip.png
│   ├── testuser1/
│   │   ├── 01-testuser1-blocked-tor-browser.png
│   │   ├── 02-testuser1-blocked-vpn-opera.png
│   │   ├── 03-testuser1-allowed-office-wifi.png
│   │   ├── 04-testuser1-allowed-tor-myaccount.png
│   │   └── 05-testuser1-allowed-mobile-hotspot.png
│   └── testuser2/
│       ├── 01-testuser2-blocked-tor-browser.png
│       ├── 02-testuser2-blocked-vpn-opera.png
│       ├── 03-testuser2-allowed-office-wifi.png
│       ├── 04-testuser2-allowed-ubuntu-vm.png
│       └── 05-testuser2-allowed-vpn-myaccount.png
└── logs/
    ├── testuser1-sign-in-logs.csv
    ├── testuser2-sign-in-logs.csv
    ├── interactive-sign-ins-with-failures.csv
    ├── interactive-sign-ins-report-only-policy.csv
    └── interactive-sign-ins-2026-05-29-to-30.csv
```

---

## Prerequisites

- Microsoft Entra ID P1 or P2 licence (P2 recommended for Identity Protection)
- Global Administrator or Conditional Access Administrator role
- At least one pilot test user account
- Known public IP address for trusted location configuration

---

## Key SC-300 Exam Concepts Demonstrated

- Conditional Access policy lifecycle (create → report-only → on)
- Named locations and trusted IP ranges
- Grant controls: MFA vs device compliance (AND vs OR logic)
- Pilot group rollout before targeting all users
- Break-glass account exclusion to prevent admin lockout
- Sign-in log analysis and the Conditional Access tab
- The What If tool for policy simulation

---

## References

- [Microsoft Entra Conditional Access documentation](https://learn.microsoft.com/en-us/entra/identity/conditional-access/)
- [SC-300 exam skills outline](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-300)
- [Named locations in Entra ID](https://learn.microsoft.com/en-us/entra/identity/conditional-access/location-condition)
- [Emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
