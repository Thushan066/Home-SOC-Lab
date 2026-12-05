# Stage 5: RDP attack from Kali

## Setup
- Attacker: Kali 192.168.56.50
- Target: win11-victim 192.168.56.20, account vboxuser, RDP enabled
- Confirmed with `net accounts` that lockout threshold was disabled before testing
- Took snapshot `rdp-enabled` before the attack

## Port scan (Nmap)

**Before enabling RDP:** all 1000 ports filtered. Windows Firewall blocking everything silently.
![Nmap scan showing all ports filtered](Screenshots/08-nmap-filtered.png)

**After enabling RDP and setting the host-only network to Private:** port 3389 open.
![Nmap scan showing port 3389 open](Screenshots/09-nmap-3389-open.png)

Wazuh showed no alert for the port scan itself, only routine background noise. Likely cause (unconfirmed): Windows Security log records logon events, not dropped network packets, so a silently-filtered scan leaves nothing for a host-based agent to report.

## Safety check before attacking
Confirmed the account lockout threshold was disabled, so repeated wrong passwords couldn't lock `vboxuser` out of the VM.
![net accounts showing lockout threshold set to Never](Screenshots/10-lockout-disabled.png)

## RDP brute-force attempt (xfreerdp3)
Ran 5 failed login attempts over about 3 minutes with wrong passwords, then 1 successful attempt with the correct password.

**The 5 failed attempts recorded by Wazuh (event 4625, rule 60122):**
![Events list showing 5 RDP logon failures](Screenshots/11-rdp-failed-events.png)

**Expanded, showing the remote source:**
![Expanded failed login event showing logon type 3 and source IP 192.168.56.50](Screenshots/12-rdp-failed-logontype3.png)

**The successful login (event 4624, "Successful Remote Logon Detected"):**
![Expanded successful login event showing logon type 10](Screenshots/13-rdp-success-logontype10.png)

## Comparison: same type of event, different signatures

| Scenario | Rule | Level | logonType | Source IP | Workstation |
|---|---|---|---|---|---|
| Local mistyped password (lock screen) | 60122 | 5 | 2 (Interactive) | 127.0.0.1 | WIN11-VICTIM |
| Remote failed RDP login | 60122 | 5 | 3 (Network) | 192.168.56.50 | kali |
| Remote successful RDP login | "Successful Remote Logon Detected" | (fill in) | 10 (RemoteInteractive) | 192.168.56.50 | kali |

## Correlation rule check
Searched `rule.groups: authentication_failed` over 24 hours: 7 hits total, all level 5 (my 5 RDP failures plus 2 unrelated PAM/syslog failures on the Wazuh server itself). No brute-force or multiple-failure correlation rule fired for 5 attempts in under 3 minutes.
![Events showing all authentication_failed hits over 24 hours, all level 5](Screenshots/14-correlation-check.png)

## Proof of successful access
The RDP session reaching the Windows desktop, confirming the attack chain completed end to end.
![Kali RDP session showing the Windows 11 desktop](Screenshots/15-rdp-session-redacted.png)

## Lessons
- Failed vs successful RDP logins use different Windows logon types (3 vs 10), even though the rule description and level for the failures were identical to a harmless local mistake. The `ipAddress` and `workstationName` fields are what actually distinguish an attack from a mistake, not the rule description.
- A silently-filtered port scan is invisible to host-based log monitoring alone. Catching it would need network-level visibility, such as firewall logs or an IDS.
- Wazuh's default rule set did not flag 5 failed logins in 3 minutes as a brute-force pattern. An analyst reading individual level-5 alerts would need to notice this manually.
- Passing a password via command line (`/p:...`) is visible in the process list on a shared machine. Fine for an isolated solo lab, not a habit for anywhere else.
