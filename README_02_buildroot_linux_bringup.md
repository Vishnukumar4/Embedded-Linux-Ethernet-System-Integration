# Buildroot and Embedded Linux Bring-Up

This README explains the Linux bring-up portion of the project, including Buildroot configuration, kernel/root filesystem generation, board boot-up, and first-level Ethernet interface validation.

## Why Buildroot Was Used

Buildroot was selected because it provides a lightweight way to generate a complete embedded Linux system. It can build:

- Cross-compilation toolchain
- Linux kernel
- Root filesystem
- BusyBox utilities
- Networking tools
- Init scripts
- Target packages

For embedded Ethernet validation, Buildroot is useful because it creates a compact Linux image with only the required tools and libraries.

## Buildroot Workflow

```text
Select ARM target
        ↓
Configure toolchain
        ↓
Configure Linux kernel
        ↓
Enable networking packages
        ↓
Generate root filesystem
        ↓
Deploy image to boot media
        ↓
Boot board and inspect logs
```

## Example Buildroot Configuration

Important configuration categories:

```text
Target Architecture  : ARM
C Library            : uClibc or glibc
Kernel               : Linux kernel enabled
Root Filesystem      : ext4 or initramfs
BusyBox              : enabled
Networking Tools     : ifconfig/ip, ping, udhcpc, netcat
Python               : enabled for automation scripts
Dropbear/OpenSSH     : optional for remote login
```

## Kernel Configuration Checks

For Ethernet bring-up, the following kernel areas were checked:

```text
Device Drivers
├── Network device support
├── Ethernet driver for target SoC
├── PHY device support
├── MII/MDIO support
└── GPIO or pinctrl support if required

Networking Support
├── TCP/IP stack
├── IPv4 support
├── Packet socket support
└── DHCP client support through user space
```

## Boot Validation

The board was validated through UART console logs.

Typical boot checks:

```bash
# Confirm kernel boot
uname -a

# Confirm root filesystem
mount

# Confirm network interfaces
ip link show

# Confirm Ethernet driver messages
dmesg | grep -i eth

# Confirm PHY link messages
dmesg | grep -i phy
```

## Ethernet Interface Bring-Up

The Ethernet interface was manually enabled first:

```bash
ip link set eth0 up
ip addr show eth0
```

Static IP configuration example:

```bash
ip addr add 192.168.1.20/24 dev eth0
ip link set eth0 up
```

DHCP example:

```bash
udhcpc -i eth0
```

## Network Service Validation

After the interface was up, basic tests were performed:

```bash
ping 192.168.1.1
ping <host_pc_ip>
arp -n
netstat -i
```

## Init Script Automation

A simple startup script can be used to configure Ethernet on boot:

```bash
#!/bin/sh

ip link set eth0 up
ip addr add 192.168.1.20/24 dev eth0
ping -c 3 192.168.1.10
```

## Common Issues Debugged

| Issue | Possible Cause | Debug Method |
|---|---|---|
| eth0 not visible | Driver/device tree issue | dmesg, kernel config |
| Link not detected | PHY/reset/clock issue | oscilloscope, PHY logs |
| IP not assigned | DHCP issue | udhcpc logs, static IP test |
| Ping fails | routing/cable/firewall issue | ARP table, tcpdump |
| Packet loss | signal integrity or driver issue | repeated ping, scope checks |

## Student Project Takeaway

This stage gave hands-on experience in embedded Linux image generation, board boot-up, kernel interface validation, and Linux network configuration. It also showed how hardware and software issues can overlap during Ethernet bring-up.
