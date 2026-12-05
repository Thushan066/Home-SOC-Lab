# Setup Log

## Day 1: Prepare the PC
- Checked virtualization: enabled
- Installed VirtualBox
- Created this repo

## Day 2: Wazuh server
- Downloaded the Wazuh v4.14.11 OVA and imported it into VirtualBox (8 GB RAM, 4 CPU, 50 GB disk)
- Network: Adapter 1 = NAT (internet), Adapter 2 = Host-only (lab network)
- Identified the adapters by MAC address: eth0 = host-only, eth1 = NAT
- Set a static IP 192.168.56.10/24 on the host-only adapter with a systemd-networkd file (`/etc/systemd/network/10-hostonly.network`), matched by MAC address
- Confirmed the static IP survives a reboot
- Logged into the Wazuh dashboard at https://192.168.56.10
- Took snapshot `clean-wazuh`

### Problems and fixes
- **"Invalid settings detected" warning in VirtualBox:** didn't investigate the exact cause. The VM started and ran normally.
- **Mouse cursor disappeared inside the VM:** the VM had captured it. Pressing Right Ctrl (the Host Key) releases it.
- **`clocksource: Long readout interval` messages on the console:** harmless kernel warnings from VirtualBox, ignored.
- **Host-only adapter had no IPv4 address:** the default config told every Ethernet adapter to use DHCP, and there is no DHCP server on the host-only network. Fixed by adding a separate config file with a static IP.
- **Browser "connection is not private" warning:** expected, Wazuh uses a self-signed certificate. Safe to proceed on an isolated lab network.

## Day 3: Windows victim and Wazuh agent
- Created a Windows 11 Enterprise evaluation VM (4 GB RAM, 4 CPU, 60 GB disk)
- Adapter 1 = NAT, Adapter 2 = Host-only, static IP 192.168.56.20 on the host-only adapter
- Installed the Wazuh agent (v4.14.11), which shows as active under Endpoints
- Took snapshot `clean-win11`

### Problems and fixes
- **Black screen, then a "Not Found" boot error:** the ISO was not mounted in the virtual DVD drive (the dialog showed DVD: not selected). Fixed by mounting the ISO and retrying the boot.
- **Forgot to add the network adapters before installing Windows:** added them afterwards under Settings > Network, with no reinstall needed.

## Day 4: First detections
- Ran tests on `win11-victim`: wrong-password logins, created a local user, added it to Administrators, then deleted it. Two test rounds (about 11:24 to 11:28, and 12:28 to 12:57)
- Found each action in Threat Hunting > Events: rule 60122 failed logon (level 5), 60109 account created (8), 60154 Administrators Group Changed (12), 60111 account deleted (8)
- Failed login detail: logon type 2, target `vboxuser`, source 127.0.0.1, tagged T1531 (Account Access Removal)
- Added screenshots to the `Screenshots` folder

### Problems and fixes
- **Dashboard showed 0 alerts at level 12 or above:** the 1-hour time window had moved past my test. Use "Last 24 hours" when taking screenshots.
- **A screenshot showed a test password:** check every screenshot for passwords before uploading.

## Day 5: Kali attacker and RDP attack
- Imported the Kali VirtualBox image (4 GB RAM, 2 CPU), Adapter 1 = NAT, Adapter 2 = Host-only
- Set static IP 192.168.56.50/24 on the host-only adapter with nmcli
- Confirmed connectivity to Wazuh with `ping -I eth1 192.168.56.10`
- Took snapshot `clean-kali`
- Ran `nmap -Pn -sV win11-victim`: all 1000 ports filtered, Windows Firewall blocking everything silently. No related alert appeared in Wazuh.
- Enabled Remote Desktop on `win11-victim` and set the host-only network profile to Private so the firewall would allow it
- Set `net accounts /lockoutthreshold:0` on `win11-victim` before testing, so repeated wrong passwords wouldn't lock the account
- Took snapshot `rdp-enabled`
- Ran 5 failed RDP login attempts with `xfreerdp3` (wrong password), then 1 successful attempt with the real password
- Compared the resulting Windows events to the earlier lock-screen test:
  - Local mistyped password: rule 60122, level 5, logon type 2, source 127.0.0.1
  - Remote failed RDP: rule 60122, level 5, logon type 3, source 192.168.56.50
  - Remote successful RDP: "Successful Remote Logon Detected" rule, logon type 10, source 192.168.56.50
- Checked for a brute-force/correlation rule with `rule.groups: authentication_failed` over 24 hours: 7 hits total, all level 5, no correlation rule fired

### Problems and fixes
- **Typed `ncmli` instead of `nmcli`:** command not found, fixed the typo.
- **Nmap scan produced no Wazuh alert:** a silently-filtered port scan leaves nothing in the Windows Security log, so a host-based agent has nothing to report.
- **RDP port 3389 stayed filtered after enabling RDP:** the host-only network was classified as Public in Windows, so the Remote Desktop firewall rule didn't apply. Fixed by setting the network profile to Private.
- **`xfreerdp /cert-ignore` failed with "Unexpected keyword":** this build of FreeRDP uses `xfreerdp3` with `/cert:ignore` syntax instead.
- **Wazuh events from earlier in the day were missing:** the Wazuh VM had been restored to the `clean-wazuh` snapshot, which also removed the agent registration. Re-deployed the agent and took a new snapshot, `wazuh-with-agent`, as the restore point going forward.

## Still to do
- Change the default Wazuh passwords
- Add Sysmon to the Windows endpoint for richer telemetry
- Consider adding an Ubuntu victim machine
