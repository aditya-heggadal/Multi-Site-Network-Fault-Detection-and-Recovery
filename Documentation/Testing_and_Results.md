# Testing and Results

This document summarizes the four controlled fault experiments described in the project report (Testing and Verification, pages 12–13).

| Experiment | Fault introduced | Observed failure | Recovery result |
|---|---|---|---|
| DNS | DNS turned OFF on `SRV-DNS-DHCP`. | `www.company.local` could not be resolved, while direct ping to `192.168.40.20` succeeded (4/4), confirming that IP connectivity remained available. | DNS turned ON; hostname resolved to `192.168.40.20` and ping by hostname succeeded (4/4). |
| DHCP | DHCP turned OFF on `SRV-DNS-DHCP`. | `PC-FINANCE-1` displayed “DHCP request failed”; no IPv4 lease was present and gateway/DNS showed `0.0.0.0`. | DHCP turned ON; client received `192.168.20.101/24`, gateway `192.168.20.1`, DNS `192.168.40.10`. |
| Static routing | HQ static route to `192.168.50.0/24` via `10.0.0.2` removed. | Local gateway `192.168.10.1` remained reachable; remote Sales host `192.168.50.100` was unreachable with 100% packet loss. | Route re-added; Sales PC returned 4/4 replies and 0% loss. |
| HTTP | HTTP turned OFF on `SRV-WEB`, DNS left ON. | `PC-ADMIN-1` browser displayed “Server Reset Connection” for `http://www.company.local`. | HTTP turned ON; company portal loaded successfully. |

## Evidence

- DNS and DHCP: outcomes are explained in the README using the observations and values recorded in the project report. DHCP screenshots are intentionally not included.
- Static routing: failure and recovery screenshots are shown in the README.
- HTTP: failure and recovery screenshots are shown in the README.

## Reproduction checklist

1. Open the relevant Packet Tracer experiment file.
2. Confirm the normal baseline state.
3. Introduce only the fault described for that experiment.
4. Record the client-side symptom and any control test.
5. Restore the affected service or route.
6. Repeat the same test and compare the result.

## Interpretation

The experiments isolate four different network dependencies: DNS name resolution, DHCP address assignment, Layer 3 forwarding through a static route, and HTTP application availability. Recovery is verified using the corresponding client-side configuration, ping, or browser test.

The project demonstrates manual fault simulation and recovery; it does not claim automated fault detection or automatic remediation.
