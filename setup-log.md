# Setup Log

# Day 1
- Checked virtualization: enabled
- Installed VirtualBox
- Created this repo

# roblems and fixes
(write anything that went wrong here, and how you fixed it)

# Day 2
- Downloaded the Wazuh v4.14.11 OVA and imported it into VirtualBox (8 GB RAM, 4 CPU, 50 GB disk)
- Network: Adapter 1 = NAT (internet), Adapter 2 = Host-only (lab network)
- Identified the adapters by MAC address: eth0 = host-only, eth1 = NAT
- Set a static IP 192.168.56.10/24 for the host-only adapter with a systemd-networkd file (/etc/systemd/network/10-hostonly.network), matched by MAC address
- Logged into the Wazuh dashboard at https://192.168.56.10

#Problems and fixes
- "Invalid settings detected" warning in VirtualBox:(write what it turned out to be, or "minor warning, VM started fine")
- clocksource "Long readout interval" messages on the console:harmless kernel warnings from VirtualBox, ignored.
- Host-only adapter had no IPv4 address:** the default config told every Ethernet adapter to use DHCP, and there is no DHCP server on the host-only network. Fixed by adding a separate config file with a static IP.
- Browser "connection is not private" warning:** expected, Wazuh uses a self-signed certificate. Safe to proceed on an isolated lab network.

# Day 3: Windows victim and Wazuh agent
- Created a Windows 11 Enterprise evaluation VM (4 GB RAM, 4 CPU, 60 GB disk)
- Adapter 1 = NAT, Adapter 2 = Host-only, static IP 192.168.56.20 on the host-only adapter
- Installed the Wazuh agent (v4.14.11), which shows as active under Endpoints
- Took snapshot `clean-win11`

#Problems and fixes
- **Black screen, then a "Not Found" boot error:** the ISO was not mounted in the virtual DVD drive (the dialog showed DVD: not selected). Fixed by mounting the ISO and retrying the boot.
- **Forgot to add the network adapters before installing Windows:** added them afterwards under Settings > Network, with no reinstall needed.

# Day 4: First detections
- Ran tests on `win11-victim`: wrong-password logins, created a local user, added it to Administrators, then deleted it. Two test rounds (about 11:24 to 11:28, and 12:28 to 12:57)
- Found each action in Threat Hunting > Events: rule 60122 failed logon (level 5), 60109 account created (8), 60154 Administrators Group Changed (12), 60111 account deleted (8)
- Failed login detail: logon type 2, target `vboxuser`, source 127.0.0.1, tagged T1531 (Account Access Removal)
- Added screenshots to the `Screenshots` folder

#Problems and fixes
- **Dashboard showed 0 alerts at level 12 or above:** the 1-hour time window had moved past my test. Use "Last 24 hours" when taking screenshots.
- **A screenshot showed a test password:** check every screenshot for passwords before uploading.

#Still to do
- Change the default Wazuh passwords
- Stage 5: add Kali and run a real attack
