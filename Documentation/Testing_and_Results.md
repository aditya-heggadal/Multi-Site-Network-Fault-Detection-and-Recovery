# Testing and Results

This document summarizes the behaviours visible in the supplied Packet Tracer evidence.

| Scenario | Client / service | Fault observation | Recovery observation |
|---|---|---|---|
| DHCP | PC-FINANCE-1 | Desktop IP Configuration displays “DHCP request failed”; IPv4 address fields are empty and the gateway is 0.0.0.0. | Capture a successful DHCP lease after restoring the DHCP service before marking this scenario fully verified. |
| Routing | PC-OPS-1 | Ping to 192.168.50.100 receives “Destination host unreachable” from 192.168.10.1, followed by a timeout; 4 packets lost. | Subsequent ping to 192.168.50.100 receives 4 replies with 0% loss. |
| HTTP | PC-ADMIN-1 | Browser access to http://www.company.local displays “Server Reset Connection”. | Browser displays the company network portal and its department list. |

## Evidence

Screenshots are stored under `docs/images/`. These captures document the observed states; they do not by themselves establish how each fault was introduced or exactly which configuration change resolved it.

## Reproduction checklist

1. Open the relevant Packet Tracer experiment file.
2. Confirm the normal baseline state.
3. Reproduce the documented fault.
4. Record client-side symptoms.
5. Restore the affected service or route.
6. Repeat the same test and compare the outcome.

## Notes

The routing recovery capture shows successful ICMP replies after an earlier failed test in the same command prompt. For DHCP, add a screenshot of the Finance client receiving a valid lease once available.
