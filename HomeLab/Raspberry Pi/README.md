# Integration of my Raspberry Pi

Status: In progress

## Overview (what and why)

I want to use this for a general lower demanding but essential sevices

## Hardware / Software / Versions

### Processor

- Chip	Broadcom BCM2712
- CPU architecture	ARM Cortex-A76 (64-bit)
- Cores / threads	4 / 4
- Clock speed	2.4 GHz
- L2 cache	512 KB per core
- L3 cache	2 MB shared

### Graphics

- GPU	VideoCore VII
- GPU clock	800 MHz
- OpenGL	OpenGL ES 3.1
- Vulkan	Vulkan 1.3
- Display outputs	2× micro HDMI (4Kp60 HDR)

### Memory and storage

- RAM	8GB LPDDR4X-4267
- Memory bus	32-bit
- RAM upgradable	No (soldered)
- Storage	microSD slot + PCIe 2.0 (via NVMe HAT)

### Connectivity

- Wi-Fi	Wi-Fi 5 (802.11ac dual-band)
- Bluetooth	Bluetooth 5.0 / BLE
- Ethernet	Gigabit (PoE+ support via HAT)
- USB-A	2× USB 3.0, 2× USB 2.0
- GPIO	40-pin standard header
- PCIe	1× PCIe 2.0 x1

### Physical and power

- Dimensions	85 × 56 × 17 mm
- Weight	~46 g
- Power input	USB-C 5V 5A (27W) recommended

## Setup Steps

1. Logged in over SSH with key-only authentication.
2. Set a Static Ip for the pi
3. Ran `sudo apt update`. It failed at first (see Troubleshooting) and worked after clearing the package cache.
4. Ran `sudo apt full-upgrade` and `sudo apt autoremove` to bring the system up to date and remove unused packages.
5. Opened firewall ports for Pi-hole, limited to the LAN only.
6. Installed Pi-hole with the official installer.
7. Chose Quad9 as upstream DNS and kept the default blocklist.
8. Tested on one device by setting its DNS to the Pi's IP before changing anything network-wide.


## Config (commands, files)

Firewall rules (ufw), with the subnet replaced by a placeholder:

```
sudo ufw allow from 192.168.X.0/24 to any port 53
sudo ufw allow from 192.168.X.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.X.0/24 to any port 443 proto tcp
```

- Port 53: DNS (TCP and UDP)
- Ports 80/443: Pi-hole admin web interface
- Port 22: SSH [LAN-only or open]
- SSH: key-only login, password login disabled, root login disabled

Pi-hole:

- Upstream DNS: Quad9
- Blocklists: default
- Query logging: default

## Troubleshooting

**`apt update` fails with "Conflicting distribution" and "File has unexpected size"**
- Cause: Debian's mirror was mid-sync and served mismatched files.
- Fix: Clear the cached package lists, then retry.
  ```
  sudo rm -rf /var/lib/apt/lists/*
  sudo apt update
  ```

**Pi-hole installer fails at "Update local cache of available packages"**
- Cause: the same `apt update` failure above.
- Fix: get `sudo apt update` working first, then rerun the installer.

**Pi-hole installed but ads not blocked on the test device**
- Cause: DNS was set on the individual Wi-Fi network instead of the adapter properties, so queries kept going to the old DNS server.
- Fix: set the DNS server in the Wi-Fi adapter's IPv4 properties.
- Other things that can cause this: a second DNS server on the device, IPv6 DNS from the router, and DNS over HTTPS in the browser.
- Diagnosis tip: check the Query Log in the Pi-hole admin page to see whether the device's queries arrive at all.

## Proccess Log (dated entries)

2026/11/30 - I am setting up Pi hole, I accidentily tried logging in through wsl. But now I am having an error with atp update where its trying to fetch a debian file. 
- Updated and cleaned up the system.
- Hit the Debian mirror error during `apt update` and fixed it by clearing the cache.
- Installed Pi-hole and verified blocking on one test device.
- Next: switch the router's DNS to the Pi, with a secondary DNS server as a fallback.

2026/12/29 - Nothing much has changed I have restarted to system a few times so I know that it works even after a power failier, but it is still running Pi-hole and nothing else. I think I want to put a managing software on this device.

## Resources / Links

- Pi-hole docs: https://docs.pi-hole.net
- Raspberry Pi OS docs: https://www.raspberrypi.com/documentation/
