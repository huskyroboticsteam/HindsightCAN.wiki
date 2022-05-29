The packets should be implemented for all boards. Information on this page reflects CAN protocol version `v1.1.0` or later.

Packet Name|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---
**Emergency Stop**|High|0xF0|Sender Group Number|Sender Serial Number|Error Code|
**Heartbeat**|High?|0xF1|Sender Group Number|Sender Serial Number|Heartbeat leniency Code*|System Timestamp (MSB)|->|System Timestamp (LSB)|
**Failure Report**|High|0xF2|Sender Group Number|Sender Serial Number|ID of Failed Packet|
**Override Protection**|High|0xF3
**Telemetry Timing**|High|0xF4|Sender Group Number|Sender Serial Number|Telemetry Type|Time between Telemetry Packets (mS) (MSB) uint32| ->|->|Time between Telemetry Packets (LSB)|
**Telemetry Pull**|Normal|0xF5|Sender Group Number|Sender Serial Number|Telemetry Type Code|
**Telemetry Report**|Normal|0xF6|Sender Group Number|Sender Serial Number| Telemetry Type Code|Data(MSB)|->|->|Data(LSB)
**LED Color**|Normal|0xF7|R Byte|G Byte|B Byte|LED Addresss|Reset RGB Routine|
**Chip Type Pull**|Normal|0xF8|Sender Group Number|Sender Serial Number
**Chip Type Response**|Normal|0xF9|Sender Group Number|Sender Serial Numbner|Chip Type

## Error Code

|Error Code Byte| Error Code Description|
|---|---|
0x00|General/Unknown Error

## Chip Type
|Chip Type|Value|#define
|--|--|--|
Template|0x00|CHIP_TYPE_TEMPLATE
STM32Fxxx|0x01|CHIP_TYPE_STM32Fxxx
PSOC4|0x02|CHIP_TYPE_PSOC_CY8C4248AZI_L485
AT90CAN|0x03|CHIP_TYPE_AT90CANxxx
Testing|0xFF|CHIP_TYPE_TESTING

## RGB Values
0x00 means off 0xFF means full brightness

## Telemetry Codes
Telemetry Type|TTC|Data Bits
|---|---|---|
Voltage|0x00|int32 (signed). mV Reading. (V Reading * 1000)
Current|0x01|int32 (signed). mA Reading. (A Reading * 1000)
Power Rail State|0x02|(u)int32. Each bit represents a bit packed bool, 1=on; 0=off
Temperature|0x03|int32 (signed). Reading in C * 1000
Angular Position|0x04|int32 (signed). Reading in degrees * 1000
GPS Latitude|0x05|uint32. (decimal latitude + 90) * 10,000,000
GPS Longitude|0x06|uint32. (decimal longitude + 180) * 10,000,000
Magnetometer Direction|0x07|int32 (signed). Compass heading * 1000
Accelerometer X|0x08|int32 (signed). Acceleration in m/s/s * 1000
Accelerometer Y|0x09|int32 (signed). Acceleration in m/s/s * 1000
Accelerometer Z|0x0A|int32 (signed). Acceleration in m/s/s * 1000
Gyro X|0x0B|int32 (signed). Degrees per second * 1000
Gyro Y|0x0C|int32 (signed). Degrees per second * 1000
Gyro Z|0x0D|int32 (signed). Degrees per second * 1000
Limit Switch Status|0x0E|(u)int32. 1=closed; 0=open.  Starting with LS bit, bit 0 represents limit switch 0 status. bit 1 represents limit switch 1 status, etc.
ADC Raw Values|0x0F|uint8 for channel number, then (u)int16 for data
GPIO State|0x10|uint8 for register number, uint8 for state of pins on that register
Chip Type|0x11|uint8 const defined for each variation of microcontroller
Quaternion W|0x12|int32 (signed). quaternion value
Quaternion X|0x13|int32 (signed). quaternion value
Quaternion Y|0x14|int32 (signed). quaternion value
Quaternion Z|0x15|int32 (signed). quaternion value
Sensor 1|0x16|Board dependent sensor value
Sensor 2|0x17|Board dependent sensor value
Sensor 3|0x18|Board dependent sensor value
Sensor 4|0x19|Board dependent sensor value
Sensor 5|0x1A|Board dependent sensor value
Sensor 6|0x1B|Board dependent sensor value

The board dependent sensor values are currently only used for the science board - please see [Science Sensors](https://github.com/huskyroboticsteam/HindsightCAN/wiki/Science-(Sensor)-Board-Packets#science-sensors).




