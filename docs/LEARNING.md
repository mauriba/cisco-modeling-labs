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

### VLAN 1
The default VLAN on every access switch port. It is sometimes used for management.
Ideally, we set every port to a different VLAN. This way, whenever a packet tagged
with VLAN 1 arrives, we know that we forgot to configure a proper VLAN on a port.

### Blackhole VLANs
A VLAN that is explicitly created as a "dead end" and assigned to all unused Access Ports.
This VLAN is never routed, so nothing can get in, or out of it.

## 01-02

### Trunk Ports (802.1Q)
Allow multiple VLANs to go through the same port.
This is achieved by "tagging" the frames with the targetted VLAN ID.

So it's not the port carrying the VLAN ID, but the data itself.

### Native VLANs
You can configure a native VLAN on a trunk port.
Frames from that VLAN go through without being tagged.
For that VLAN, the port pretty much behaves like in access mode.
