These packets are made for the Motor Units


Packet Name|Direction|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---|---|
**Mode Set**|Recieve|Normal|0x00|Mode Set Byte|
||||0x01
**Chip Type Response**|Send|Normal|0x02|Sender Serial Number|Sender Chip Type
**Motor PWM & Direction**|Receive|Normal|0x03|PWM & Direction int32_t MSB| LSB|
**Motor PID Position Target**|Receive|Normal|0x04|Target to 1000th degree int32_t MSB|->|->|LSB|
**P Coefficient Set**|Receive|Normal|0x05|P Coefficient* int32_t MSB|->|->|LSB|
**I Coefficient Set**|Receive|Normal|0x06|I Coefficient* int32_t MSB|->|->|LSB|
**D Coefficient Set**|Receive|Normal|0x07|D Coefficient* int32_t MSB|->|->|LSB|
**Initialize with Mode (not implemented yet)**|Receieve|Normal|0x08|
**Limit Switch Alert**|Send|High|0x09|Sender Serial Number|Limit Switch Status|
**Encoder Pulse Per Joint Revolution Set**|Receieve|Normal|0x0A|Encoder Pulse per joint Rev uint32_t MSB|->|->|LSB
**Maximum Joint Revolutions Set**|Receive|Normal|0x0B|Maximum Joint Rotation in quarter rotation|
**Initialize Encoder**|Receive|Normal|0x0C|Initilization Packet|
