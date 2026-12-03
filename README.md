# Home SOC Lab
**Thushan Miuranga (Undergraduate Student)**

A home Security Operations Center lab I'm building to learn
detection, log analysis and incident response.

#Goal
Build a small SOC using Wazuh (SIEM), monitor Windows and Linux
machines, run attacks from Kali, and document what gets detected.

#Hardware
- Intel i9-13th gen, 32 GB RAM
- 1 TB SSD (VMs), 1 TB HDD 
- Host OS: Windows 11, Hypervisor: VirtualBox

#Lab network
| Machine | IP |
|---|---|
| Wazuh server | 192.168.56.10 |
| Windows victim | 192.168.56.20 |
| Ubuntu victim | 192.168.56.30 |
| Kali attacker | 192.168.56.50 |

#Progress
- [x] Stage 1: Install VirtualBox, create GitHub repo
- [x] Stage 2: Wazuh server
- [x] Stage 3: Windows agent
- [x] Stage 4: Generate and find events
- [ ] Stage 5: Add Kali and attack

#Write-ups
- [Setup log](setup-log.md)
- [Stage 4: first detections](stage4-first-detections.md)

#Evidence
Wazuh flagged adding a new user to the Administrators group at level 12 (high severity).

![User created and Administrators group change](Screenshots/04-user-created-admin-change.png)
