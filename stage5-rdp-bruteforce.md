# Stage 5: RDP attack from Kali

## Setup
- Attacker: Kali 192.168.56.50
- Target: win11-victim 192.168.56.20, account vboxuser, RDP enabled
- Confirmed with `net accounts` that lockout threshold was disabled before testing
- Took snapshot `rdp-enabled` before the attack

## Port scan (Nmap)
- `nmap -Pn -sV 192.168.56.20`: all 1000 ports filtered, Windows Firewall blocking everything silently
- After enabling RDP and setting the host-only network profile to Private, `nmap -Pn -p 3389` showed port 3389 open (ms-wbt-server)
- Wazuh showed no alert for the port scan itself, only routine background noise
- Likely cause (unconfirmed): Windows Security log records logon events, not dropped network packets, so a silently-filtered scan leaves nothing for a host-based agent to report

## RDP brute-force attempt (xfreerdp3)
- 5 failed login attempts over about 3 minutes with wrong passwords
- 1 successful login with the correct password

## Comparison: same type of event, different signatures

| Scenario | Rule | Level | logonType | Source IP | Workstation |
|---|---|---|---|---|---|
| Local mistyped password (lock screen) | 60122 | 5 | 2 (Interactive) | 127.0.0.1 | WIN11-VICTIM |
| Remote failed RDP login | 60122 | 5 | 3 (Network) | 192.168.56.50 | kali |
| Remote successful RDP login | "Successful Remote Logon Detected" | (fill in) | 10 (RemoteInteractive) | 192.168.56.50 | kali |

## Correlation rule check
Searched `rule.groups: authentication_failed` over 24 hours: 7 hits total, all level 5. No brute-force or multiple-failure correlation rule fired for 5 attempts in under 3 minutes.

## Lessons
- Failed vs successful RDP logins use different Windows logon types (3 vs 10), even though the rule description and level for the failures were identical to a harmless local mistake. The `ipAddress` and `workstationName` fields are what actually distinguish an attack from a mistake, not the rule description.
- A silently-filtered port scan is invisible to host-based log monitoring alone. Catching it would need network-level visibility, such as firewall logs or an IDS.
- Wazuh's default rule set did not flag 5 failed logins in 3 minutes as a brute-force pattern. An analyst reading individual level-5 alerts would need to notice this manually.
- Passing a password via command line (`/p:...`) is visible in the process list on a shared machine. Fine for an isolated solo lab, not a habit for anywhere else.
