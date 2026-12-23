# Multi-Site Enterprise Network Fault Detection and Recovery

A Cisco Packet Tracer project that demonstrates fault simulation, troubleshooting, and service recovery in a multi-department enterprise network.

## Overview

The simulated company network includes departments such as Operations, Finance, Administration, Sales, and Technical Support. The project focuses on observing how service and connectivity failures affect end users, then verifying recovery after the affected configuration or service is restored.

## Fault scenarios

### 1. DHCP failure
The Finance client is configured to obtain its IPv4 settings dynamically. During the failure scenario, the client reports **“DHCP request failed”** and does not receive its expected IPv4 configuration.

### 2. Routing failure
The Operations client is used to test reachability between network segments. The failure case shows **“Destination host unreachable”** responses and packet loss. The recovery case shows successful replies after routing is restored.

### 3. HTTP service failure
The Administration client accesses the company portal at `http://www.company.local`. During the failure case, the browser reports **“Server Reset Connection”**. The recovery case displays the company network portal.

## Repository contents

- `Packet_Tracer_Files/` — Cisco Packet Tracer simulations.
- `docs/images/` — selected screenshots showing fault and recovery evidence.
- `Documentation/` — experiment notes, test observations, and configuration references.

## How to open the project

1. Install Cisco Packet Tracer (the project was prepared using Packet Tracer 9.0.1).
2. Clone or download this repository.
3. Open the main `.pkt` simulation from `Packet_Tracer_Files/`.
4. Use the experiment files and screenshots to reproduce and inspect each scenario.

## Verification

The demonstrations use:
- Client IP configuration checks for DHCP.
- ICMP ping tests for inter-network reachability.
- Web browser access to the company portal for HTTP.

## Notes

This repository documents simulated fault and recovery scenarios in Cisco Packet Tracer. The screenshots show observed outcomes. They should not be interpreted as proof of automated fault detection or automatic recovery unless a specific automation mechanism is separately documented.

## Author

Aditya Dattatreya Heggadal
