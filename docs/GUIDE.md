# GUIDE to the Labs

## Devices

L2 switch: IOSvL2
Router: IOSv
L3 switch: IOSvL2 (enable routing in CLI)
Firewal: FortiGate

## Local Area Network

LAN networks are assigned in format 10.X.Y.0 /24. 

X must be replaced by a number in steps of ten that corresponds to the location number:

- Location 10 corresponds to 10.10.Y.0.0 /24
- Location 20 corresponds to 10.20.Y.0.0 /24

Y is to be replaced by a number in steps of ten, which defines the network to be used at the location:

- Network 10 at location 10 equals 10.10.10.0 /24
- Network 20 at location 10 equals 10.10.20.0 /24


The IP addresses to be used for end devices always start from 10.X.Y.63 - 10.X.Y.128. 

- Default gateway in LAN direction is always 10.X.Y.1
- HSRP or VRRP: VIP 10.X.Y.1, Active node 10.X.Y.2, Backup node 10.X.Y.3

## Loopback interfaces

A loopback address is a special IP address used by a device to communicate with itself.
- assign as host address (/32)
- within range 10.254.Y.0/16
- loopback addresses are assigned consecutively, ideally they correspond to the device ID. If device IDs occur twice, Y is replaced as follows: Router 0, Layer 3 Switch 1, Firewall 2.
- if the routing is OSPF, Y is always replaced by the area ID in which the device is located.
- if the device is connected to different OSPF areas, the smallest area ID is always used.

## Transfer networks

Use the IDs of the Layer 3 end devices involved in the third octet:
- Between R1 and DSW1 - 10.252.11.0 /30
- Between R1 and R2 - 10.252.12.0 /30
- Between FW1 and FW2 - 10.252.12.0 /30

If IDs occur more than once in the transfer network, the next free subnetwork is used or the IDs are swapped:
- Between R1 and R2 - 10.252.12.0 /30
- Between DSW1 and DSW2 - 10.252.12.4 /30
- Between R1 and R2 - 10.252.21.0 /30
- Between DSW1 and DSW2 - 10.252.21.4 /30
