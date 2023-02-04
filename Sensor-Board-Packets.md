These packets are made for the IMU Board and all similar sensor boards.


Packet Name|Direction|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---|---|
**Read Operation Mode**|Receive|Normal|0x00|<Insert Parameters> <Insert Datatype>|
**Write Operation Mode**|Receive|Normal|0x01|Test|ing|
**Send Operation Mode**|Send|Normal|0x02|
**Query Calibration Status**|Receive|Normal|0x3|
**Send Calibration Status**|Send|Normal|0x4|
**Read Accelerometer Offset**|Receive|Normal|0x10|
**Read Magnetometer Offset**|Receive|Normal|0x11|
**Read Gyroscope Offset**|Receive|Normal|0x12|
**Read Radius Offset**|Receive|Normal|0x13|
**Write Accelerometer Offset**|Receive|Normal|0x14|
**Write Magnetometer Offset**|Receive|Normal|0x15|
**Write Gyroscope Offset**|Receive|Normal|0x16|
**Write Radius Offset**|Receive|Normal|0x17|
**Send Accelerometer Offset**|Send|Normal|0x18|
**Send Magnetometer Offset**|Send|Normal|0x19|
**Send Gyroscope Offset**|Send|Normal|0x1A|
**Send Radius Offset**|Send|Normal|0x1B|

# Packet Details
Additional information of the packet

## Calibrate IMU
This packet lets you calibrate the IMU <WRITE REAL EXPLANATION>

## Documentation Table Example
This is an example table
Servo|Servo Type|Servo Constant|Defined value
---|---|---|---
Lazy Susan|Continuous|CAN_SCIENCE_SERVO_LAZY_SUSAN|0x0
Cup lids|Positional|CAN_SCIENCE_SERVO_LIDS|0x1
Microscope focus|Continuous|CAN_SCIENCE_SERVO_MICROSCOPE|0x2

