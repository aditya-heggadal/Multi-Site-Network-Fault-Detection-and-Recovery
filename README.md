# Multi-Site Enterprise Network Fault Detection and Recovery

A Cisco Packet Tracer project demonstrating four controlled network fault experiments, troubleshooting, and service recovery in a multi-department enterprise network.

## Overview

The simulated company network represents departments including Finance, Operations, Administration, Sales, and Technical Support. Each experiment introduces one fault in a separate copy of the Packet Tracer project, observes its effect from an end device, restores the affected service or route, and verifies recovery.

## Fault experiments

### 1. DNS service failure

**Procedure:** DNS was turned OFF on `SRV-DNS-DHCP`, while DHCP and other network services remained available. From `PC-FINANCE-1`, the domain name was pinged and then the web-server IP address was pinged directly.

**Observed failure:** `ping www.company.local` returned a name-resolution error (“could not find host”). A direct ping to `192.168.40.20` succeeded with 4/4 replies, showing that IP connectivity to the web server remained available.

**Recovery:** DNS was turned ON. The domain name resolved to `192.168.40.20` and the ping returned 4/4 replies.

### 2. DHCP service failure

**Client:** `PC-FINANCE-1`

| Failure | Recovery |
|---|---|
| ![DHCP failure](dhcp_failure.png) | ![DHCP recovery](docs/images/dhcp_recovery.jpg) |

**Failure:** With DHCP disabled, Packet Tracer displayed “DHCP request failed”; the client had no IPv4 lease and the gateway/DNS fields showed `0.0.0.0`.

**Recovery:** After DHCP was turned ON and the client requested a fresh lease, it received `192.168.20.101/24`, gateway `192.168.20.1`, and DNS `192.168.40.10`. The recovery screenshot is extracted from Figure 4 on page 12 of the project report.

### 3. Static routing failure

**Client:** `PC-OPS-1`

| Failure | Recovery |
|---|---|
| ![Routing failure](routing_failure.png) | ![Routing recovery](routing_recovery.png) |

**Procedure:** The HQ static route to `192.168.50.0/24` via next hop `10.0.0.2` was removed.

**Observed failure:** The local HQ gateway `192.168.10.1` remained reachable, while the remote Sales host `192.168.50.100` returned “Destination host unreachable” and 100% packet loss.

**Recovery:** The static route was re-added. The Sales PC then responded with 4/4 replies and 0% loss.

### 4. HTTP service failure

**Client:** `PC-ADMIN-1`

| Failure | Recovery |
|---|---|
| ![HTTP failure](http_failure.png) | ![HTTP recovery](http_recovery.png) |

**Procedure:** HTTP was turned OFF on `SRV-WEB` while DNS remained ON. The client attempted to open `http://www.company.local`.

**Observed failure:** The browser displayed “Server Reset Connection”.

**Recovery:** HTTP was turned ON again and the company portal loaded successfully.

## Repository structure

- `Packet_Tracer_Files/` — main simulation and separate DHCP, routing, and HTTP experiment files.
- `docs/images/` — DHCP recovery evidence extracted from the project report.
- Root-level PNG files — failure and recovery screenshots for DHCP, routing, and HTTP.
- `Documentation/` — project notes and test results.

## How to run

1. Install Cisco Packet Tracer (the project was prepared using version 9.0.1).
2. Clone or download this repository.
3. Open `Packet_Tracer_Files/Multi_Site_Network_Fault_Detection_FINAL.pkt`.
4. Use the experiment files and this README to inspect the individual fault scenarios.
5. Reproduce the fault and recovery steps in the relevant experiment copy.

## Technologies demonstrated

- Cisco Packet Tracer
- IPv4 addressing and subnetting
- DHCP and DNS
- Static routing
- ICMP / ping diagnostics
- HTTP service
- Enterprise network design and troubleshooting

## Scope

This repository documents controlled fault simulation and manual recovery. It does not claim automated fault detection or automatic remediation.

## Author

Aditya Dattatreya Heggadal
