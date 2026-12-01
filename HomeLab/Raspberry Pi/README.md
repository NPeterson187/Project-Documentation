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

<img width="369" height="103" alt="ufw status" src="https://github.com/user-attachments/assets/4fb1b6b4-9f26-4d4b-ac2e-06862ce82e21" />


## Troubleshooting



## Proccess Log (dated entries)

2026/11/30 - I am setting up Pi hole, I accidentily tried logging in through wsl. But now I am having an error with atp update where its trying to fetch a debian file. 

## Resources / Links
