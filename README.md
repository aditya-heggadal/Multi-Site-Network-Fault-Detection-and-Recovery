# Multi-Site Enterprise Network Fault Detection and Recovery

A Cisco Packet Tracer project demonstrating fault simulation, troubleshooting, and recovery in a multi-department enterprise network.

## Overview

The simulated company network includes departments such as Operations, Finance, Administration, Sales, and Technical Support. The project focuses on observing how connectivity and service failures affect end users, then verifying recovery after the affected service or routing configuration is restored.

## Fault scenarios and evidence

### 1. DHCP failure

The Finance client (PC-FINANCE-1) reports **“DHCP request failed”** and does not receive its expected IPv4 configuration.

| Failure | Recovery |
|---|---|
| ![DHCP failure](dhcp_failure.png) | ![DHCP recovery](docs/images/dhcp_recovery.jpg) |

The recovery capture is taken from Figure 4 on page 12 of the project report. After DHCP was re-enabled, PC-FINANCE-1 received `192.168.20.101/24`, gateway `192.168.20.1`, and DNS `192.168.40.10`.

### 2. Routing failure and recovery

The Operations client (PC-OPS-1) receives **“Destination host unreachable”** responses when attempting to reach `192.168.50.100`. The recovery capture shows four successful replies and zero packet loss after connectivity is restored.

| Failure | Recovery |
|---|---|
| ![Routing failure](routing_failure.png) | ![Routing recovery](routing_recovery.png) |

### 3. HTTP service failure and recovery

The Administration client (PC-ADMIN-1) accesses the company portal at `http://www.company.local`. During the failure case, the browser reports **“Server Reset Connection”**. After recovery, the company network portal loads.

| Failure | Recovery |
|---|---|
| ![HTTP failure](http_failure.png) | ![HTTP recovery](http_recovery.png) |

## Repository contents

- `Packet_Tracer_Files/` — main Cisco Packet Tracer simulation and focused DHCP, routing, and HTTP experiments.
- Root-level PNG files and `docs/images/` — selected screenshots showing fault and recovery evidence, including the DHCP recovery capture extracted from the project report.
- `Project_Notes.md` — project architecture and troubleshooting notes.
- `Testing_and_Results.md` — observed outcomes and verification notes.

## How to run

1. Install Cisco Packet Tracer (prepared using version 9.0.1).
2. Clone or download this repository.
3. Open the main `.pkt` simulation from `Packet_Tracer_Files/`.
4. Use the experiment files and documentation to inspect the individual scenarios.

## Technologies demonstrated

- Cisco Packet Tracer
- IPv4 addressing
- DHCP
- IP routing
- ICMP / ping diagnostics
- HTTP service access
- Enterprise network design

## Scope and evidence note

This repository documents simulated fault and recovery scenarios. The screenshots show observed client-side outcomes. They do not, by themselves, establish automated fault detection or automatic remediation; such functionality should only be claimed if it is implemented and separately documented.

## Author

Aditya Dattatreya Heggadal
