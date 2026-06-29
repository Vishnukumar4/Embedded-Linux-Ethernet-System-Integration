# Python Test Automation

This README explains the Python automation framework developed to validate Ethernet connectivity and TCP/IP protocol behavior on the embedded Linux ARM SBC.

## Automation Objective

Manual Ethernet testing is useful during early bring-up, but it is not repeatable enough for multiple board revisions. Python automation was used to make the test process consistent, measurable, and easy to rerun.

The automation framework validates:

- Interface availability
- Ping connectivity
- TCP client/server communication
- Payload correctness
- Repeated connection behavior
- Timeout handling
- Log collection
- Revision-based regression results

## Automation Flow

```text
Start Test Script
        ↓
Read Board Configuration
        ↓
Check Host Connectivity
        ↓
Run Ping Test
        ↓
Run TCP Socket Test
        ↓
Run Repeated Regression Loop
        ↓
Collect Logs
        ↓
Generate CSV Summary
        ↓
Print PASS/FAIL Result
```

## Example Project Scripts

```text
scripts/
├── ping_test.py
├── tcp_client.py
├── tcp_server.py
├── network_regression.py
└── collect_logs.py
```

## Ping Test Script Example

```python
import subprocess
import csv
from datetime import datetime

TARGET_IP = "192.168.1.20"
COUNT = "10"

result = subprocess.run(
    ["ping", "-c", COUNT, TARGET_IP],
    stdout=subprocess.PIPE,
    stderr=subprocess.PIPE,
    text=True
)

status = "PASS" if result.returncode == 0 else "FAIL"

with open("results/ping_results.csv", "a", newline="") as f:
    writer = csv.writer(f)
    writer.writerow([datetime.now(), TARGET_IP, COUNT, status])

print(f"Ping test result: {status}")
```

## TCP Server Example

```python
import socket

HOST = "0.0.0.0"
PORT = 5000

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind((HOST, PORT))
server.listen(1)

print("TCP server waiting for connection...")
conn, addr = server.accept()
print(f"Connected by {addr}")

data = conn.recv(1024)
print(f"Received: {data.decode()}")

conn.sendall(b"ACK")
conn.close()
server.close()
```

## TCP Client Example

```python
import socket

TARGET_IP = "192.168.1.20"
PORT = 5000
MESSAGE = b"ETHERNET_VALIDATION_PACKET"

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.settimeout(5)
client.connect((TARGET_IP, PORT))
client.sendall(MESSAGE)
response = client.recv(1024)
client.close()

if response == b"ACK":
    print("TCP test PASS")
else:
    print("TCP test FAIL")
```

## Regression Test Matrix

The automation script can run the same test multiple times.

| Test Case | Description | Pass Criteria |
|---|---|---|
| Interface check | Confirm board IP responds | Interface reachable |
| Ping test | Send ICMP packets | 0% or acceptable packet loss |
| TCP connect | Open socket connection | Connection succeeds |
| Payload test | Send/receive known data | ACK received |
| Repeated loop | Run test N times | No intermittent failures |
| Log capture | Save test result | CSV/log generated |

## Example CSV Output

```text
timestamp,board_revision,target_ip,test_name,result,notes
2026-06-01 10:15:01,RevA,192.168.1.20,ping,PASS,0_percent_loss
2026-06-01 10:15:09,RevA,192.168.1.20,tcp_socket,PASS,ack_received
2026-06-01 10:16:02,RevB,192.168.1.21,ping,PASS,stable
2026-06-01 10:16:11,RevB,192.168.1.21,tcp_socket,PASS,ack_received
```

## Why Python Was Useful

Python was useful because it made it easy to:

- Run shell commands
- Create TCP clients and servers
- Parse logs
- Store CSV results
- Compare board revisions
- Automate repeated tests
- Build quick validation utilities

## Student Project Takeaway

This automation framework improved the reliability of the Ethernet bring-up process. It turned one-time manual tests into repeatable regression tests and made it easier to compare behavior across hardware revisions.
