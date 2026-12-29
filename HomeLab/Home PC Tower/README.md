# Integration of my home PC


## Overview (what and why)

I have my old-ish PC I used for gaming. I want to integrate it into my homelab that way i can run more demanding services. To save power I want to be able to turn it on when ever i need it so it is not on all the time. I also want to be able to host game servers like a minecraft server for friends. additionaly I want to set up a VM so I can use it to game wihtout haveing a super good computer.

## Hardware / Software / Versions

OS: Windows 11

CPU: AMD Ryzen 7700

Graphix: Nvidia 4070 super

RAM: 32 GB DDR5

Sotrage: Samsung 980 Pro 2Tb SSD & 1TB HDD


## Setup Steps

1. BIOS settings (before install)
Virtualization enabled (Intel VT-x/VT-d or AMD SVM/IOMMU)
Wake-on-LAN enabled (Power on by PCI-E / Resume by PCI-E / Wake on LAN)
ErP / Deep Sleep disabled (can cut power to the NIC when off)
Above 4G Decoding enabled (for GPU passthrough later)
CSM disabled (UEFI boot), Secure Boot disabled, Fast Boot disabled
Boot order: USB first for the install
Restore on AC Power Loss: Power Off
2. Install Proxmox VE
Download the Proxmox VE ISO and flash it to a USB drive.
Boot the USB using the UEFI: entry in the one-time boot menu.
At the GRUB menu, press e on Install Proxmox VE (Graphical), add nomodeset to the end of the linux line, and boot with Ctrl+X / F10.
Select the correct target disk (the installer wipes it). Unplug any drive with data on it first.
Set country/timezone, root password, hostname, and a static IP.
3. Network
Proxmox binds to the wired NIC (nic0), so an Ethernet cable to the main router is required.
Wi-Fi is not supported by default and Wake-on-LAN does not work over Wi-Fi.
4. First login
Open https://(computerIP):8006 from another computer on the same network.
Log in as root with the password set during install.
5. Repositories and updates
[ ] Disable the enterprise repos (pve-enterprise, ceph-enterprise)
[ ] Add the No-Subscription repo
[ ] Refresh and upgrade, then reboot
6. Wake-on-LAN
Install ethtool and check the NIC supports it.
Enable it and make it persistent (see Config below).
Shut the tower down from the web UI and send a magic packet from a laptop on the same network.
7. First VM (Debian test)
local > ISO Images > Download from URL, using the Debian amd64 netinst ISO link.
Create VM: name debian-test, Qemu Agent checked, 32 GB SCSI disk, 2 cores (CPU type host), 2048 MB RAM, bridge vmbr0 with VirtIO.
Start the VM, open the Console, and run the Debian installer (SSH server + standard system utilities, no desktop).
After install, shut down, set the CD/DVD drive to "Do not use any media", and start the VM again.
Install the guest agent inside the VM.

## Config (commands, files)

Find the IP from the console:

ip a


Wake-on-LAN:

apt install ethtool
ethtool nic0
ethtool -s nic0 wol g


Make it persistent in /etc/network/interfaces, under the nic0 entry:

post-up /usr/sbin/ethtool -s nic0 wol g


Apply:

ifreload -a


Reset the root password from the console if forgotten:

passwd root

## Troubleshooting

Installer hangs at "Loading initial ramdisk"
Symptom: hung for a long time right after GRUB, on both the Graphical entry and with two different USB sticks.
Ruled out: USB stick (tried a second one) and RAM (MemTest86 passed).
Cause: the Nvidia GPU / boot graphics path.
Fix that worked: using the cpu integrated graphics and using the motherboards video port and setting: nvidia-drm.modeset=0 pci=noaer
Other things to try if it returns: nomodeset on the linux line, remove quiet splash=silent to see messages, Terminal UI entry, monitor on motherboard video port (iGPU), nvidia-drm.modeset=0 pci=noaer, Above 4G Decoding / Resizable BAR / VT-d off for the install.

Wi-Fi bridge attempt (did not work)
I tried using a spare Netgear WNDR3700 as a wireless repeater. Its repeater function uses WDS, which the main router would also need to support, so it failed.
It also changed subnets (192.168.1.x vs 10.0.0.x) and locked me out of the Netgear until I factory reset it (hold reset about 10 seconds).
Takeaway: run a cable. If that is impossible, use powerline adapters or flash DD-WRT/OpenWRT for a real client bridge mode.

Web UI unreachable
Symptom: ip a showed nic0 as NO-CARRIER / state DOWN and vmbr0 down, even though vmbr0 had 10.0.0.170/24.
Cause: no Ethernet cable was plugged in. Proxmox uses the wired NIC, not Wi-Fi.
Fix: plug the tower into the main router with an Ethernet cable.

## Proccess Log (dated entries)

2026/12/10 - I have done a lot with the tower. I turned it into a proxmox server that I can power on whenever and I have already made a test linux VM. Now I need to add a VPN so I can accese it anywhere securly.

2026/12/29 - I added a ubuntu container to the proxmox server and set up an ai that analyzes curling (the sport) games. My dad wanted me to figure out its capabilites with his clubs systems, so I used my setup to assist.

2026/12/29 - I added a new 1 Terabyte hard drive. I dont know what I might do with the system at this poit but I think I want to add some sort of monitoring software so I can view the pi and this computer.

## Resources / Links

Resources / Links
Proxmox VE downloads: https://www.proxmox.com/en/downloads
Proxmox VE documentation: https://pve.proxmox.com/pve-docs/
MemTest86: https://www.memtest86.com
Debian downloads: https://www.debian.org/download
