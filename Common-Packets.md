The packets should be implemented for all boards

Packet Name|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---
**Emergency Stop**|High|0xF0|Sender Serial Number|Error Code*|
**Heartbeat**|High?|0xF1|Sender Serial Number|Heartbeat leniency Code*|System Timestamp (MSB)|->|System Timestamp (LSB)|
**Failure Report**|High|0xF2|Sender Serial Number|ID of Failed Packet|
**Override Protection**|High|0xF3
**Telemetry Timing**|High|0xF4|Sender Serial Number|Telemetry Type|Time between Telemetry Packets (mS) (MSB) uint32| ->|->|Time between Telemetry Packets (LSB)|
**Telemetry Pull**|Normal|0xF5|Sender Serial Number|Telemetry Type Code|
**Telemetry Report**|Normal|0xF6|Sender Serial Number| Telemetry Type Code|Data(MSB)|->|->|Data(LSB)
**LED Color**|Normal|0xF7|R Byte|G Byte|B Byte|LED Addresss|Reset RGB Routine|
**Chip Type Pull**|Normal|0xF8|
**Chip Type Response**|Normal|0xF9|



