# Learning

This file is going to track my learning progress.
Whenever I learn a new vocab or concept, I am going to
add a short summary here for future reference.

## 01-01

### Layer 2
The switching layer, where network devices are being addressed by their MAC.

### VLANs
Virtual LANs that logically divide a single physical network.

### Access Ports
The ports on a switch where end devices are plugged into.
Access ports set a VLAN tag.

### VLAN 1
The default VLAN on every new access switch port. It is sometimes used for management.
Ideally, we set every port to a different VLAN. This way, whenever a packet tagged
with VLAN 1 arrives, we know that we forgot to configure a proper VLAN on a port.

### Blackhole VLANs
A VLAN that is explicitly created as a "dead end" and assigned to all unused Access Ports.
This VLAN is shut down (aka, not being switched or routed), so nothing can get in, or out of it.
Furthermore, as every other access port is either configured to a proper VLAN, or defaults
to VLAN 1, devices in the blackhole VLAN can never receive broadcast traffic of any other VLAN.

## 01-02

### Trunk Ports (802.1Q)
Allow multiple VLANs to go through the same port.
Since access ports tag the incoming frames with the respective VLAN ID,
trunk ports can read that information and decide whether they should
let the information through.

### Native VLANs
You can configure a native VLAN on a trunk port.
Frames that are not being tagged (e.g. switching management traffic)
Frames from that VLAN go through without being tagged.
For that VLAN, the port pretty much behaves like in access mode.

## 01-03

### Link Aggregation Control Protocol (LACP)
Link aggregation, also known as "bundling", "bonding", "channeling" or "teaming",
is the process of combining multiple physical network connections in parallel.
- increases total throughput
- provides redundancy

The LACP is an automated method to control the bundling of several physical links together to form
a single logical link. It allows dynamic negotiation of the specific links for neighboring devices.
- automatic failover
- dynamic configuration

A port can be configured as either *active* or *passive*:
- active: the port initiates synchronization for the protocol - speaks regardless
- passive: the port waits until it is spoken to
