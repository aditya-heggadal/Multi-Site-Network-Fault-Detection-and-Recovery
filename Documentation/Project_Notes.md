# Project Notes

## Network purpose

The simulation represents a multi-department enterprise network with users in Operations, Finance, Administration, Sales, and Technical Support. A company portal is provided at `http://www.company.local`.

## Demonstrated technologies

- IPv4 client addressing
- DHCP
- IP routing between network segments
- ICMP reachability testing
- HTTP service access through a browser
- Cisco Packet Tracer simulation

## Fault isolation approach

### DHCP
Check the client IPv4 configuration first. A missing lease and a default gateway of `0.0.0.0` indicate that the client has not received its expected DHCP configuration. Then inspect the DHCP service, pool parameters, VLAN or broadcast domain, and any required relay configuration.

### Routing
Use pings to distinguish local gateway reachability from remote-subnet reachability. Inspect router interfaces, route entries, next hops, and return paths when a remote destination becomes unreachable.

### HTTP
Separate name-resolution and IP connectivity issues from the application service itself. Check that the server is reachable, the HTTP service is enabled, and the browser is using the expected host name.

## Limitations of current evidence

The screenshots demonstrate client-visible failures and successful recovery for routing and HTTP. The exact fault-injection commands and recovery configuration should be added from the actual Packet Tracer topology/configuration before claiming a specific root cause. The evidence currently available does not prove automated monitoring or automatic remediation.
