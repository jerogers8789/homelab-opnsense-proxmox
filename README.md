# Home Network: OPNsense on Proxmox

**Status:** Live. OPNsense became my primary home router on December 24, 2026.

I run my home internet through an OPNsense firewall that runs as a virtual machine on a Beelink mini PC with Proxmox VE. My old TP-Link router now works only as a Wi-Fi access point, and OPNsense handles DNS filtering with Unbound blocklists. Before the cutover, a Raspberry Pi 5 running Pi-hole did that job.

> **About the addresses in this repo:** Every IP address and subnet shown here is an **example** from a private range. They are not my real network addresses. Hostnames, MAC addresses, Wi-Fi names, and serial numbers are left out on purpose.

## Why I built it

- **See all of my traffic.** Before this, the consumer router sat in front of everything, so my home server could only see its own traffic. On December 23, 2026, I tried putting my managed switch upstream of the TP-Link to watch more traffic and lost internet. That led me to the full-visibility design: make the home server the router and firewall.
- **Practice real firewall work.** Routing, DHCP, DNS, firewall rules, and traffic reporting are the same skills small-business networks need.
- **Keep what already worked.** The TP-Link kept providing Wi-Fi, so I didn't need new wireless hardware.

## Network diagram

Example addressing only.

```mermaid
flowchart LR
    ISP["ISP cable modem"] --> WAN

    subgraph PVE["Beelink mini PC: Proxmox VE"]
        WAN["WAN bridge<br/>(physical NIC 1)"] --> OPN["OPNsense VM<br/>firewall, DHCP,<br/>DNS filtering (Unbound blocklists)<br/>LAN gateway 192.168.10.1"]
        OPN --> LANB["LAN bridge<br/>(physical NIC 2)<br/>Proxmox host 192.168.10.10"]
    end

    LANB --> SW["Managed 2.5GbE switch<br/>192.168.10.2"]
    SW --> AP["TP-Link Archer AX20<br/>Access Point mode"]
    SW --> WIRED["Wired devices"]
    AP --> WIFI["Wireless devices"]
```

| Role | Example address |
| --- | --- |
| LAN subnet | `192.168.10.0/24` |
| OPNsense LAN (default gateway) | `192.168.10.1` |
| DHCP pool | `192.168.10.100` – `192.168.10.240` |
| Proxmox host management | `192.168.10.10` |
| Managed switch | `192.168.10.2` |

## Hardware and software

| Item | Role |
| --- | --- |
| ISP cable modem | Internet connection |
| Beelink mini PC (Intel N150, about 16 GB RAM, 512 GB SSD, two Ethernet ports) | Proxmox host and router hardware |
| Proxmox VE 9.3.1 | Hypervisor |
| OPNsense 26.7 (VM: 2 vCPU, 4 GiB RAM, 32 GiB disk, ZFS) | Firewall, router, DHCP, DNS filtering |
| Managed switch (8 × 2.5GbE + 1 × 10G SFP+) | LAN switching |
| TP-Link Archer AX20 (Wi-Fi 6) | Wi-Fi access point (was the router until Dec 24, 2026) |
| Raspberry Pi 5 (4 GB), Raspberry Pi OS Lite 64-bit | First DNS filter with Pi-hole v6 (Dec 1, 2026, until OPNsense took over DNS filtering) |

## Design decisions

- **OPNsense on Proxmox.** The Beelink has two Ethernet ports, so one can be WAN and the other LAN. Running the firewall as a VM lets me snapshot it before changes and roll back if something breaks, without buying a separate firewall appliance.
- **Separate WAN and LAN bridges.** Each physical port gets its own Proxmox bridge. The WAN bridge has no IP address on Proxmox, so the host isn't exposed on the internet side.
- **TP-Link in Access Point mode.** Access Point mode turns off the TP-Link's routing and DHCP, which frees the gateway address for OPNsense and leaves one DHCP server on the network. Wi-Fi keeps working from the same device.
- **DNS filtering on the firewall.** I started with Pi-hole on a Raspberry Pi 5, which blocked ads, trackers, and known-bad domains for every device on the network. After the cutover I moved filtering into OPNsense's Unbound DNS blocklists, so filtering, DNS reporting, and the firewall all live in one place, with one less device to maintain.
- **Backups before changes.** After the cutover I downloaded the OPNsense configuration backup and took a Proxmox snapshot of the working firewall VM.

## Build summary

1. **Built Pi-hole (Dec 1, 2026).** Assembled the Raspberry Pi 5 with its active cooler, flashed Raspberry Pi OS Lite, connected over SSH, set a static address, installed Pi-hole v6, and pointed the router's DHCP DNS setting at it. A test lookup of a known ad domain returned `0.0.0.0`.
2. **Prepared Proxmox.** Created a WAN bridge on the first NIC and kept the LAN bridge on the second. Downloaded the OPNsense ISO and checked its SHA-256 hash.
3. **Created the firewall VM.** Gave it 2 vCPU, 4 GiB RAM, and a 32 GiB disk, attached one virtual NIC to each bridge, and installed OPNsense on ZFS.
4. **Fixed the interface assignment.** The first boot swapped WAN and LAN. I reassigned them from the console and set a temporary LAN address so it wouldn't collide with the TP-Link, which was still the router.
5. **Ran the setup wizard.** Set the time zone and WAN to DHCP, and turned off hardware checksum, TSO, and LRO offloading for stability with virtual NICs.
6. **Cut over (Dec 24, 2026, 11:33 AM PT).**
   - Switched the TP-Link to Access Point mode.
   - Set the OPNsense LAN to the gateway address with DHCP enabled.
   - Moved the modem cable from the TP-Link to the Beelink's WAN port.
   - Power-cycled the modem so it would hand its lease to the new firewall.
   - Confirmed internet access and the OPNsense web interface.
7. **Polished after cutover.** Installed the QEMU guest agent plugin, applied firmware updates, downloaded the configuration backup, and took a `baseline-working` snapshot.
8. **Added visibility.** Turned on Unbound DNS blocklists and DNS reporting, and enabled NetFlow with the local collector so I can review traffic per device.

More detail: [docs/build-notes.md](docs/build-notes.md)

## Troubleshooting and lessons learned

| Problem | Cause | Fix |
| --- | --- | --- |
| OPNsense came up with WAN and LAN reversed | Interface order inside the VM didn't match the Proxmox bridges | Reassigned WAN and LAN from the console menu |
| The OPNsense web interface timed out on the temporary LAN address | A leftover DHCP client process from before the swap kept overwriting the static address | Rebooted, which cleared the stale process |
| Lost internet when I put the switch upstream of the router (Dec 23) | The switch can't see or control traffic that the router handles in front of it | Made the Proxmox host the router and moved the TP-Link to Access Point mode |
| `ping` to the Pi returned only an IPv6 address | The default ping preferred IPv6 | Used `ping -4` to get the IPv4 address the router needed |
| First Pi-hole block test failed | Typed an incomplete IP address | Retested with the full address |
| The DHCP pool included the Pi's static address | No reservation yet | Added a DHCP reservation for the Pi |

**Lessons learned**

- Plan the cutover order. Change the old router to AP mode before giving its address to the new firewall.
- Keep a way back in. The console let me fix the interface assignment when the web interface wasn't reachable.
- Test DNS filtering directly against the resolver before pointing clients at it.
- Snapshot a working firewall before changing it.
- Don't reboot the Proxmox host casually once it carries the home internet.

## What's next

- Suricata intrusion detection in alert-only mode.
- Layer 7 application visibility (after giving the firewall VM more memory).
- VLAN segmentation for main, lab, and IoT networks across OPNsense and the managed switch.
- A finished reference guide PDF of this build.

## Screenshots

Screenshots and photos are available on request. I left them out here because the originals show real addresses and device details.
