# Ethernet and TCP/IP Validation

This README describes the Ethernet validation strategy used after embedded Linux was successfully brought up on the ARM SBC.

## Validation Goal

The goal was to prove that the Ethernet interface worked correctly from physical link detection up to application-level TCP/IP communication.

The validation covered:

- Ethernet link status
- IP address configuration
- ARP behavior
- ICMP ping
- TCP socket communication
- Basic throughput behavior
- Packet loss and stability
- Repeatability across hardware revisions

## Test Setup

```text
Host PC
IP: 192.168.1.10
        │
        │ Ethernet Cable / Switch
        │
ARM SBC
IP: 192.168.1.20
```

## Validation Layers

Ethernet testing was performed layer by layer.

| Layer | Validation Method |
|---|---|
| Physical Layer | Link LED, PHY status, oscilloscope checks |
| Data Link Layer | MAC address, ARP table |
| Network Layer | Static IP, DHCP, ping |
| Transport Layer | TCP client/server tests |
| Application Layer | Python socket automation |

## Basic Link Validation

Commands used on the target:

```bash
ip link show eth0
ethtool eth0
cat /sys/class/net/eth0/carrier
```

Expected result:

```text
carrier = 1
interface state = UP
valid MAC address detected
```

## IP Configuration Validation

Static IP test:

```bash
ip addr add 192.168.1.20/24 dev eth0
ip link set eth0 up
```

DHCP test:

```bash
udhcpc -i eth0
```

## Ping Test

```bash
ping -c 10 192.168.1.10
```

Measured items:

- Packet transmitted
- Packet received
- Packet loss percentage
- Minimum latency
- Average latency
- Maximum latency

Example result format:

| Test | Expected Result | Status |
|---|---|---|
| Link up | eth0 carrier detected | PASS |
| Static IP | IP assigned manually | PASS |
| Host ping | 0% packet loss | PASS |
| DHCP | IP assigned by server | PASS |
| TCP server | Connection accepted | PASS |

## TCP Socket Validation

A Python TCP server was run on the target board and a TCP client was run on the host PC.

Server behavior:

```text
Open socket
Bind to IP and port
Listen for connection
Accept client
Receive payload
Send acknowledgment
Close connection
```

Client behavior:

```text
Connect to target IP
Send test payload
Wait for response
Validate received data
Log result
```

## Example TCP Test Payloads

```text
HELLO_ETHERNET_TEST
REVISION_A_TEST_PACKET
TCP_LOOPBACK_VALIDATION
NETWORK_STRESS_TEST_001
```

## Protocol Behavior Checked

The automation scripts checked:

- Connection success/failure
- Timeout behavior
- Repeated connection stability
- Payload integrity
- Response correctness
- Basic latency trends
- Failure logs for debugging

## Revision-to-Revision Testing

The same test suite was run across multiple hardware revisions.

Example format:

| Hardware Revision | Link Up | Ping | TCP Test | Notes |
|---|---|---|---|---|
| Rev A | PASS | PASS | PASS | Baseline validated |
| Rev B | PASS | PASS | PASS | Same config reused |
| Rev C | PASS | Intermittent | PASS | PHY reset timing checked |

## Debug Observations

Typical issues observed during Ethernet validation:

- PHY link delay after boot
- DHCP timeout before interface fully initialized
- Static IP conflict with host network
- Packet loss due to bad cable or switch port
- Incorrect default route
- Firewall blocking host-side TCP server/client

## Student Project Takeaway

This validation stage helped connect embedded Linux configuration with real network behavior. It showed that successful Ethernet bring-up requires checking the full chain: hardware link, Linux driver, IP configuration, transport protocol, and application communication.
