The packets should be implemented for all boards

Packet Name|Packet ID|Priority|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---
**Emergency Stop**|0xF0|High|Sender Serial Number|Error Code*|
**Heartbeat**|0xF1|High?|Sender Serial Number|Heartbeat leniency Code*|System Timestamp (MSB)|->|System Timestamp (LSB)|
**Failure Report**|0xF2|High|Sender Serial Number|ID of Failed Packet|
**Override Protection**|0xF3|High
**Telemetry Timing**|0xF4|High|Sender Serial Number|Telemetry Type|Time between Telemetry Packets (mS) (MSB) uint32| ->|->|Time between Telemetry Packets (LSB)|
**Telemetry Pull**|0xF5|Normal|Sender Serial Number|Telemetry Type Code|
**Telemetry Report**|0xF6|Normal|Sender Serial Number| Telemetry Type Code|Data(MSB)|->|->|Data(LSB)
**LED Color**|0xF7|Normal|R Byte|G Byte|B Byte|LED Addresss|Reset RGB Routine|
**Chip Type Pull**|0xF8|Normal
**Chip Type Response**|0xF9|Normal



