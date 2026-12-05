# Home SOC Lab

**Thushan Miuranga (Undergraduate Student)**

A home Security Operations Center lab I'm building to learn detection, log analysis and incident response.

## Goal
Build a small SOC using Wazuh (SIEM), monitor a Windows endpoint, run attacks from Kali, and document what gets detected.

## Hardware
- Intel i9 13th gen, 32 GB RAM, RTX 4070 Super
- 1 TB SSD (VMs), 1 TB HDD (ISOs and backups)
- Host: Windows 11, hypervisor: VirtualBox

## Lab network
| Machine | IP | Status |
|---|---|---|
| Wazuh server | 192.168.56.10 | Running |
| Windows 11 victim | 192.168.56.20 | Running, Wazuh agent active |
| Kali attacker | 192.168.56.50 | Running |

## Progress
- [x] Stage 1: Install VirtualBox, create GitHub repo
- [x] Stage 2: Wazuh server
- [x] Stage 3: Windows agent
- [x] Stage 4: Generate and find events
- [x] Stage 5: Add Kali and attack

## Write-ups
- [Setup log](setup-log.md)
- [Stage 4: first detections](stage4-first-detections.md)
- [Stage 5: RDP attack from Kali](stage5-rdp-bruteforce.md)

## Evidence
Wazuh flagged adding a new user to the Administrators group at level 12 (high severity).

![User created and Administrators group change](Screenshots/04-user-created-admin-change.png.png)
