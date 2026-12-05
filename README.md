# Home SOC Lab

A self-built Security Operations Center lab using Wazuh (SIEM),
a monitored Windows endpoint, and Kali Linux as an attacker, to
practice detection engineering and incident analysis.

## What this demonstrates
- Deployed and configured a SIEM (Wazuh) from scratch
- Onboarded a Windows endpoint and analyzed its security events
- Ran real attacks (port scanning, RDP brute-force) and compared
  how they appear in logs vs a harmless local mistake
- Found and documented a genuine detection gap: Wazuh's default
  ruleset did not flag 5 failed RDP logins in 3 minutes as a
  brute-force pattern

## Architecture
![Network diagram](Screenshots/00-network-diagram.png)

## Key finding (the headline result)
The same Windows event ID (4625) looks identical at the rule level
whether it's a typo at the keyboard or a remote attacker — only the
`ipAddress` and `workstationName` fields tell them apart. See
[Stage 5 write-up](docs/stage5-rdp-bruteforce.md) for the full
comparison.

## Lab details
[hardware, network table — what you already have]

## Build log and write-ups
- [Setup log](docs/setup-log.md) — day-by-day build notes
- [Stage 4: first detections](docs/stage4-first-detections.md)
- [Stage 5: RDP attack from Kali](docs/stage5-rdp-bruteforce.md)

## Tools used
Wazuh 4.14, VirtualBox, Windows 11, Kali Linux, Nmap, xfreerdp3
