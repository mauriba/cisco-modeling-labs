# VRF

- Configuration of the corresponding transfer networks between the routers
- Connection of access switches ASW1 and ASW2 according to drawing
- Configuration of virtual routing and forwarding for the required interfaces
- Each access switch receives the IP address .10
- Use static routing (NOT ip default gateway) for the switches
- ASW1 and ASW2 should be able to reach each other via ICMP ping over a VRF on routers R1 and R2

Additional task 1 (only if requested by your trainer):
- Add another switch ASW3 and connect it to R1.
- Add another switch ASW4 and connect it to R2.
- ASW3 receives the same IP address as ASW1.
- ASW4 receives the same IP address as ASW2.
- ASW3 and ASW4 should be able to reach each other via ICMP ping using an additional VRF on routers R1 and R2.
