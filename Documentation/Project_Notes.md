# Project Notes

## Project purpose

This Cisco Packet Tracer simulation represents a multi-department enterprise network with Finance, Operations, Administration, Sales, and Technical Support users. The company portal is accessed through `http://www.company.local`.

The report documents four controlled fault experiments. Each fault is introduced in a separate copy of the Packet Tracer project so one experiment does not affect the others.

## Experiments

### DNS service failure
- DNS is disabled on `SRV-DNS-DHCP`.
- `PC-FINANCE-1` cannot resolve `www.company.local`.
- A direct ping to web-server IP `192.168.40.20` still succeeds, isolating the issue to name resolution.
- DNS is re-enabled and the domain name resolves to `192.168.40.20`.

### DHCP service failure
- DHCP is disabled on `SRV-DNS-DHCP`.
- `PC-FINANCE-1` reports “DHCP request failed” and has no valid IPv4 lease.
- DHCP is re-enabled and a fresh request gives the client `192.168.20.101/24`, gateway `192.168.20.1`, and DNS `192.168.40.10`.

### Static routing failure
- The HQ route to `192.168.50.0/24` via `10.0.0.2` is removed.
- The local gateway `192.168.10.1` remains reachable, but remote Sales host `192.168.50.100` becomes unreachable.
- The route is restored and the remote host responds successfully.

### HTTP service failure
- HTTP is disabled on `SRV-WEB` while DNS remains enabled.
- `PC-ADMIN-1` attempts to access `http://www.company.local` and receives “Server Reset Connection”.
- HTTP is re-enabled and the company portal loads.

## Troubleshooting principles

- **DNS:** Compare hostname resolution with direct IP reachability to separate name-resolution failure from basic connectivity.
- **DHCP:** Inspect the client lease, address, subnet mask, default gateway, and DNS fields; verify the DHCP service and pool.
- **Routing:** Test the local gateway separately from a remote subnet and inspect route entries and next hops.
- **HTTP:** Verify name resolution and IP reachability separately from the HTTP service state.

## Scope and limitations

The project demonstrates fault injection and manual recovery in Packet Tracer. The report's evidence demonstrates observed client-side results; it does not establish automated monitoring or automatic remediation.
