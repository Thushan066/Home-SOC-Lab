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
- **"Invalid settings detected" warning in VirtualBox:** (write what it turned out to be, or "minor warning, VM started fine")
- **Mouse cursor disappeared inside the VM:** the VM had captured it. Pressed Right Ctrl (the Host Key) to release it.
- **clocksource "Long readout interval" messages on the console:** harmless kernel warnings from VirtualBox, ignored.
- **Host-only adapter had no IPv4 address:** the default config told every Ethernet adapter to use DHCP, and there is no DHCP server on the host-only network. Fixed by adding a separate config file with a static IP.
- **Browser "connection is not private" warning:** expected, Wazuh uses a self-signed certificate. Safe to proceed on an isolated lab network.

#Still to do
- Confirm the static IP survives a reboot
- Change the default passwords
- Take the clean-wazuh snapshot
