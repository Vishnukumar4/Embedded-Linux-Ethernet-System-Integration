# Hardware Debugging and Results

This README documents the hardware-level debugging and validation methodology used during Ethernet bring-up.

## Debugging Goal

Ethernet bring-up can fail at many levels. A software command may show that the interface is down, but the root cause could be hardware reset, PHY clocking, MDIO communication, cable connection, Linux driver configuration, or IP setup.

This project used both software logs and hardware instruments to debug issues systematically.

## Debug Tools Used

| Tool | Purpose |
|---|---|
| UART serial console | Kernel boot logs and Linux shell access |
| Oscilloscope | Clock, reset, and signal-level checks |
| Logic analyzer | Digital signal observation and timing checks |
| Linux dmesg | Driver and PHY detection logs |
| ip/ifconfig | Interface configuration checks |
| ping | ICMP connectivity validation |
| Python scripts | Automated network test execution |

## Debugging Checklist

```text
Power rails stable
        ↓
Board boots Linux
        ↓
UART console available
        ↓
Ethernet driver loads
        ↓
PHY is detected
        ↓
Link carrier is detected
        ↓
IP address is configured
        ↓
Host ping succeeds
        ↓
TCP socket test succeeds
```

## Hardware-Level Checks

### 1. Power and Reset

The first check was to confirm that the board powered up correctly and that reset signals behaved as expected.

Observed signals:

- Board power rail
- Ethernet PHY reset
- Processor reset
- Boot status GPIO or LED

### 2. Ethernet Clocking

Ethernet PHY/MAC interfaces depend on proper clocking. Oscilloscope checks were used to confirm that required clock signals were present and stable.

Typical checks:

```text
Reference clock present
Clock frequency correct
No obvious clock dropout
Reset released after stable clock
```

### 3. Link Status

The link was checked through both hardware and Linux:

```bash
cat /sys/class/net/eth0/carrier
ip link show eth0
ethtool eth0
```

Expected result:

```text
carrier = 1
state = UP
```

## Software Debug Commands

```bash
dmesg | grep -i eth
dmesg | grep -i phy
ip addr show eth0
ip route
arp -n
ping -c 10 <host_ip>
```

## Example Result Table

| Validation Item | Method | Result |
|---|---|---|
| Linux boot | UART console | PASS |
| Ethernet interface visible | `ip link show` | PASS |
| PHY detected | `dmesg` logs | PASS |
| Link carrier | `/sys/class/net/eth0/carrier` | PASS |
| Static IP | manual config | PASS |
| Host ping | ICMP test | PASS |
| TCP socket | Python client/server | PASS |
| Regression testing | Python automation | PASS |

## Common Issues and Fixes

| Issue | Debug Method | Resolution |
|---|---|---|
| Interface missing | Kernel log inspection | Enabled correct Ethernet driver |
| Link down | Oscilloscope and PHY status | Checked cable, reset, and clock |
| DHCP timeout | udhcpc logs | Used static IP for isolation |
| Ping fails | ARP and routing check | Corrected subnet/IP configuration |
| TCP timeout | Python logs | Confirmed port/firewall settings |
| Intermittent failure | Repeated regression | Checked PHY reset timing |

## Hardware Revision Validation

The test flow was repeated across multiple board revisions.

| Board Revision | Ethernet Link | Ping | TCP Test | Notes |
|---|---|---|---|---|
| Rev A | PASS | PASS | PASS | Initial bring-up successful |
| Rev B | PASS | PASS | PASS | Same automation reused |
| Rev C | PASS | PASS | PASS | Regression validated |

## Result Summary

The final system successfully demonstrated:

- Embedded Linux boot on ARM SBC
- Ethernet interface detection
- TCP/IP networking
- Python-based protocol validation
- Repeatable test automation
- Hardware debugging methodology
- Multi-revision validation process

## Student Project Takeaway

This part of the project strengthened practical hardware/software debugging skills. It showed that embedded networking problems must be debugged across multiple layers, from physical signals and reset timing to Linux drivers and TCP/IP application behavior.
