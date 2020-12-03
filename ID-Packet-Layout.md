# Specification

11-bit CAN addresses (or IDs) are split up into 3 parts:
|0|0000|000000|
|---|---|---|
|Priority indicator, 0 for high priority, 1 for normal priority|Device Group (receiver), i.e. power distribution boards, motor units, telemetry boards|Device serial number, usually set by SMD switches.  Each board within a device group has a unique serial number, but not unique to devices in other groups|

# Message scope

Using both device groups and serial numbers, any board on the rover can be uniquely addressed.  This would require the follow CAN controller hardware filters for normal and high priorities, i.e. 6 total filters:
|Broadcast Type| Device Group | Serial Number
|---|---|---|
|Broadcast|0x0|0x0|
|Group Broadcast|Unique|0x3F|
|Individual Message|Unique|Unique

Data packets would start as follows:

**Byte 0** is the Packet ID

**Bytes 2-7** General purpose data bytes, the use of which are specified by the packet description.

|Packet Scope| Packet ID range|
|---|---|
|Group Packets|0x00 ... 0xEF|
|Common Packet|0xF0 ... 0xFF|
