# Multi-Site Enterprise Network Fault Detection and Recovery

A Cisco Packet Tracer project demonstrating four controlled network fault experiments, troubleshooting, and service recovery in a multi-department enterprise network.

## Overview

The simulated company network represents departments including Finance, Operations, Administration, Sales, and Technical Support. Each experiment introduces a specific fault, observes its effect from an end device, restores the affected service or route, and verifies recovery.

## Fault experiments

### 1. DNS service failure

**Purpose:** Demonstrate how a DNS service failure prevents users from accessing a server by its domain name, even when basic IP connectivity is still working.

**Fault introduced:** The DNS service on `SRV-DNS-DHCP` was switched OFF. From `PC-FINANCE-1`, the user attempted to ping `www.company.local`.

**What happened:** The hostname could not be resolved, so the PC could not translate `www.company.local` into the web server's IP address. To check whether the whole network or web server was down, the web server was pinged directly using its IP address, `192.168.40.20`. That ping succeeded with 4 replies out of 4. This confirms that IP connectivity to the web server was available and the problem was specifically DNS name resolution.

**Recovery:** The DNS service was switched ON again. The PC was then able to resolve `www.company.local` to `192.168.40.20`, and the ping by hostname succeeded with 4 replies out of 4.

**Conclusion:** DNS translates human-readable domain names into IP addresses. When DNS is unavailable, users may be unable to reach services by name even though the destination is reachable by IP address.

### 2. DHCP service failure

**Client:** `PC-FINANCE-1`

**Fault introduced:** The DHCP service on `SRV-DNS-DHCP` was switched OFF and the Finance PC was set to obtain its IPv4 configuration automatically.

**What happened:** The client displayed “DHCP request failed”. Since the DHCP server was unavailable, the PC could not obtain an IPv4 address, subnet configuration, default gateway, or DNS server through DHCP. The gateway and DNS fields showed `0.0.0.0`.

**Recovery:** The DHCP service was switched ON again and the client requested its configuration. It then received IPv4 address `192.168.20.101/24`, default gateway `192.168.20.1`, and DNS server `192.168.40.10`.

**Conclusion:** DHCP automatically provides clients with their network configuration. If the DHCP service is unavailable, clients may not receive the settings required to communicate on the network.

### 3. Static routing failure

**Client:** `PC-OPS-1`

| Failure | Recovery |
|---|---|
| ![Routing failure](routing_failure.png) | ![Routing recovery](routing_recovery.png) |

**Fault introduced:** The HQ static route to `192.168.50.0/24` via next hop `10.0.0.2` was removed.

**What happened:** The local HQ gateway `192.168.10.1` remained reachable, but the remote Sales host `192.168.50.100` returned “Destination host unreachable” and 100% packet loss. This showed that local connectivity was working while the route to the remote network was missing.

**Recovery:** The static route was added again. The Sales PC then responded with 4 replies out of 4 and 0% packet loss.

**Conclusion:** Static routes tell routers how to reach remote networks. Removing a required route prevents traffic from reaching destinations beyond that route.

### 4. HTTP service failure

**Client:** `PC-ADMIN-1`

| Failure | Recovery |
|---|---|
| ![HTTP failure](http_failure.png) | ![HTTP recovery](http_recovery.png) |

**Fault introduced:** The HTTP service on `SRV-WEB` was switched OFF while DNS remained ON. The client attempted to open `http://www.company.local`.

**What happened:** The browser displayed “Server Reset Connection”. The hostname could still be used, but the web server was not providing the HTTP service.

**Recovery:** The HTTP service was switched ON again. The company portal then loaded successfully in the browser.

**Conclusion:** A working DNS service and network connection do not guarantee that an application is available. The HTTP service itself must also be running.

## Repository structure

- `Packet_Tracer_Files/` — main simulation and separate DHCP, routing, and HTTP experiment files.
- Root-level PNG files — routing and HTTP failure/recovery screenshots.
- `Documentation/` — project notes and testing results.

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
