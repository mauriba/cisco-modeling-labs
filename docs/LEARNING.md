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

## 01-05

### Spanning-Tree
The spanning tree protocol is a network protocol. Given a root bridge (switch), spanning
tree calculates the quickest paths to that root bridge from all other bridges (switches).
Links that do not belong to any quickest path are then deactivated.
- disables loops within the switching network
- allows redundant paths to exist within a network
- path cost = sum of port cost along the path

Risks:
- creates a lot of network traffic, also allowing hackers to potentially analyze the network from it
- different devices have slightly-different implementations, resulting in annoying bugs
- only one link to the destination is enabled (designated), so there is no load balancing possible
- relatively slow convergence time (-> time it takes after a topology change for the network to be stable)
- Cisco often runs PVST+, resulting in one spanning tree per VLAN, which can add up quickly ...

### Multiple Spanning Tree (MSTP)
Successor of RSTP (Rapid STP).

RSTP provides
- a faster convergence time by introducing the "alternative port" and "backup port" for fast failover
- point-to-point connections: faster transitioning for ports that are directly connected with other devices
- edge ports: directly connect to end devices without any delay

On top of that, MSTP allows
- grouping of VLANs into Multiple Spanning Tree Instances (MSTIs), thereby improving scalability and efficiency
- grouping of switches into MST regions

MST regions: Switches only exchange STP-like information within their region. Among their neighbors, they find switches in their region if the following fields match
- MST configuration name
- MST configuration revision number
- MST instance to VLAN mapping table
- MST is an open standard (portability)

### Bridge Protocol Data Units BPDUs
- Bridge ID: priority and MAC address identifying the sending switch
- Root Bridge ID: the unique identifier for the network's central or root bridge
- Path cost: cost of the path to the root
- Port ID: identifies the specific port involved in the network

## 02-01

### Layer 3
The Network Layer, responsible for communication between networks.
Usually uses IP addresses and routing to find out where a packet needs to go.

### Routed ports
Ports operating on Layer 3. They are assigned an IP address and subnet mask.
Usually, a package is being routed through that port if the IP address is within the
subnet of that routed port.

## 02-02

### Subinterfaces / turnking on routers
Routers are Layer 3 devices, usually routing between interfaces.
However, trunk ports to a router may allow multiple VLANs from a switching network.

Subinterfaces can be used to route between multiple VLANs arriving at the same physical interface.
They work by stripping away the VLAN tag from the frame and then processing the packet as if
it arrived at a physical interface.

## 02-03

### Routing Tables
An internal database used by routers to decide where to send incoming packets
depending on their destination IP address.

A routing entry is called a route. It's essentially a tuple of a network cidr and the destination
where to forward packets for that particular network (e.g. 10.10.10.0/255 -> 10.252.12.2)

For every incoming packet, the router follows these steps:
1. Extract the destination IP
2. Look through the routing table for the most specific route
3. Follow the route (either a next-hop IP or an outgoing interface)

### Static Routing
Static routes that have been manually added to the route table.

### Loopback IP Address
On network devices, you can set up loopback interfaces, virtual interfaces without a physical port.
They represent a single host IP, hence using a /32 network mask.

They can be used for
- Management IPs (reachable from anywhere)
- Router IDs (in dynamic routing protocols)
- Test interfaces (for pings etc.)

## 02-04

### Dynamic routing
Protocols exist that allow routers to exchange routing information
with each other, therbeby dynamically computing route tables for the networks.

### OSPF
Open Shortest Path First is a dynamic routing protocol. Routers advertize their routes
to their neoghbors using Link State Advertisements (LSAs). Different OSPF areas help
mitigate the traffic, since in-area traffic is not being propagated to other areas.
- efficiency (in-area LSAs)
- stability (a change within a region does not affect other regions)
- scalability (by adding new areas and connecting them wiht the core)

## 02-06

### AS
An autonomous system is a network of networks usually maintained by the same party. Within the AS,
routing between those networks happens via pre-defined routing protocols and configurations.

These autonomous systems can then be connected to other autonomous systems (networks of
networks not managed by us). Usually via the internet.

### Internal and external BGP
BGP (Border Gateway Protocol) is primariliy used as an external routing protocol (eBGP)
to advertize routing information across autonomous systems. The autonomous system's number
is attached to the advertizements for loop protection. Advertizement behavior can be further
refined using policies.

Nonetheless, BGP can also be used as an internal routing protocol (iBGP) within one
autonomous system.

### Prefix Lists
A prefix list allows a router to filter networks via IP addresses.
Networks can be permitted or denied.

`ip prefix-list <name> seq <sequence> permit|deny <network>/<mask> [ge <x>] [le <y>]`

### Route summarization
If multiple consecutive routes have the same next-hop IP, they can be summarized into bigger
routes: `aggregate-address 10.10.30.0 255.255.254.0 summary-only`

## 02-07

### Default gateways
Devices can have a so-called default gateway configured. All packets those destination address
does not match any of the device's routes, will be forwarded to the default gateway, usually
a router connected to other networks or the internet.

### Redundancy
The concept of consciously adding separate copies of the same pieces into the architecture,
for the sake of:
- fast and reliable failover in case of an outage
- scalability via traffic distribution

Network redundancy can involve:
- multiple links/paths/routes to the same destination
- devices configured in the exact same way, being able to handle the work of the other in case of a failure

### HSRP

The Hot Standby Router Protocol is a protocol developed by Cisco. It aims for high-available routers
by hiding their real IP addresses via a virtual IP that is shared among those routers. This way,
multiple routers can handle the traffic to the same virtual IP address and take over in
case of a failure.

## 05-01

### VRF
Virtual Routing and Forwarding (VRF) is a virtualization technique for routers.
Just like VLANs allow one physical switch to serve multiple logical switching networks,
VRF allows one physical router to serve multiple logical routing networks. As such,
interfaces and routes are assigned a VRF instance, allowing for logical network isolation
and IP address usage between VRF instances.
