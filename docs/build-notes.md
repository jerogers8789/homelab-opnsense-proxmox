# Build Notes

Example addressing only. Real addresses, hostnames, MAC addresses, and Wi-Fi names are left out.

## Pi-hole on Raspberry Pi 5 (December 1, 2026)

- Assembled the Pi 5, mounted the active cooler, and connected the fan to the fan header.
- Flashed Raspberry Pi OS Lite (64-bit) with Raspberry Pi Imager, set the locale, and enabled SSH before first boot.
- Connected over SSH from Windows PowerShell and ran system updates, which installed a newer kernel. Rebooted.
- Set a static IPv4 address with NetworkManager and confirmed it was permanent.
- Installed Pi-hole v6 with the default blocklist.
- Tested directly: a lookup of a known ad domain against Pi-hole returned `0.0.0.0`.
- Set the router's DHCP primary DNS to Pi-hole and left the secondary DNS blank.
- Added a DHCP reservation for the Pi later the same day.
- Confirmed the dashboard showed the service active and clients sending queries.

## OPNsense VM on Proxmox (December 24, 2026)

| Setting | Value |
| --- | --- |
| vCPU | 2 (type host) |
| Memory | 4096 MiB |
| Disk | 32 GiB |
| Machine | q35 |
| Network | Two VirtIO NICs: WAN bridge and LAN bridge |
| Guest agent | Enabled |
| Start at boot | Enabled |

Steps:

1. Created the WAN bridge with no IP on Proxmox.
2. Verified the OPNsense ISO checksum.
3. Created and installed the VM on ZFS.
4. Swapped WAN and LAN from the console and set a temporary LAN IP with DHCP off.
5. Rebooted to clear a stale DHCP client that kept replacing the temporary IP.
6. Completed the setup wizard and disabled NIC offloading.
7. Cut over: TP-Link to AP mode, OPNsense LAN set as gateway with DHCP, modem cable moved to the WAN port, modem power-cycled.
8. Installed the guest agent plugin, updated firmware, backed up the configuration, and snapshotted the VM.
9. Enabled Unbound DNS blocklists, DNS reporting, and NetFlow with local reporting.

## Checking one device's traffic

- **Find devices:** DHCP leases, the ARP table, and custom host labels in OPNsense.
- **See domains a device looked up or had blocked:** Unbound DNS reporting, filtered by client.
- **See bytes, remote addresses, and ports:** NetFlow reporting (Insight), filtered by the device's IP.
- **See live connections:** firewall states and the live firewall log.
- **Capture packets:** packet capture on the LAN interface, filtered by host, downloaded as a `.pcap`.
- **Identify a cloud IP:** match the DNS lookup just before the connection in the DNS report.
