# Home SOC Lab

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
- [ ] Stage 2: Wazuh server
- [ ] Stage 3: Windows agent
- [ ] Stage 4: Generate and find events
- [ ] Stage 5: Add Kali and attack
