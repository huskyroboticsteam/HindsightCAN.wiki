These packets are made for the Motor Units


Packet Name|Direction|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---
**Mode Set**|Recieve|Normal|0x00
|||0x01
**Chip Type Response**|Send|Normal||0x02
**Motor PWM & Direction**|Receive|Normal||0x03|
**Motor PID Position Target**|Receive|Normal||0x04|
**P Coefficient Set**|Receive|Normal||0x05|
**I Coefficient Set**|Receive|Normal||0x06|
**D Coefficient Set**|Receive|Normal||0x07|
**Initialize with Mode (not implemented yet)**|Receieve|Normal||0x08|
**Limit Switch Alert**|Send|High|0x09
**Encoder Pulse Per Joint Revolution Set**|Receieve|Normal||0x0A|
**Maximum Joint Revolutions Set**|Receive|Normal||0x0B
**Initialize Encoder**|Receive|Normal|0x0C
