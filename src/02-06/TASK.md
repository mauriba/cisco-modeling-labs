# BGP

- Configuration of all interfaces as Layer 3 interfaces in accordance with the specifications in the diagram
- Router R1 receives the IP address .10 in the site network
- Router R3 receives the IP address .10 in the site network
- Configuration of the corresponding transfer networks between R1, R2, and R3
- Establishment of connectivity between locations 10 and 20 with dynamic BGP routing
- Configuration of loopback addresses on R1 to R3
- Authentication of dynamic routing
- R1 and R3 should be able to reach each other with their location network IPs via ICMP ping


Additional task 1 (only if requested by your trainer):
- Solve the task without including the transfer networks in BGP by establishing BGP peering via the loopback IP addresses.

Additional task 2 (only if requested by your trainer):
- Add the following networks to R1:
- 10.10.30.0/24
- 10.10.31.0/24
- 10.10.32.0/24
- 10.10.40.0/24
- Add the following network to R3:
- 192.168.100.0/24
- Ensure on R2 that
- R3 only learns the network 10.10.10.0/24
- R2 only distributes the networks 10.10.30.0/24 and 10.10.31.0/24 as a /23 prefix
