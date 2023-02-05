These packets are made for the IMU Board and all similar sensor boards.


Packet Name|Direction|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---|---|
**Read Operation Mode**|Receive|Normal|0x00|
**Write Operation Mode**|Receive|Normal|0x01| Operation Mode uint8_t |
**Send Operation Mode**|Send|Normal|0x02| Operation Mode uint8_t |
**Query Calibration Status**|Receive|Normal|0x03|
**Send Calibration Status**|Send|Normal|0x04| Calibration Status uint8_t |
**Read Accelerometer Offset**|Receive|Normal|0x10| 
**Read Magnetometer Offset**|Receive|Normal|0x11|
**Read Gyroscope Offset**|Receive|Normal|0x12|
**Read Radius Offset**|Receive|Normal|0x13|
**Write Accelerometer Offset**|Receive|Normal|0x14| X Acceleration Offset MSB int16_t | X Acceleration Offset LSB | Y Acceleration Offset MSB int16_t| Y Acceleration Offset LSB | Z Acceleration Offset MSB int16_t | Z Acceleration Offset LSB |
**Write Magnetometer Offset**|Receive|Normal|0x15| X Magnetometer Offset MSB int16_t | X Magnetometer Offset LSB | Y Magnetometer Offset MSB int16_t| Y Magnetometer Offset LSB | Z Magnetometer Offset MSB int16_t | Z Magnetometer Offset LSB |
**Write Gyroscope Offset**|Receive|Normal|0x16| X Gyroscope Offset MSB int16_t | X Gyroscope Offset LSB | Y Gyroscope Offset MSB int16_t| Y Gyroscope Offset LSB | Z Gyroscope Offset MSB int16_t | Z Gyroscope Offset LSB |
**Write Radius Offset**|Receive|Normal|0x17| Acceleration Radius MSB int16_t | Acceleration Radius LSB | Magnetometer Radius MSB int16_t | Magnetometer Radius LSB |
**Send Accelerometer Offset**|Send|Normal|0x18| X Acceleration Offset MSB int16_t | X Acceleration Offset LSB | Y Acceleration Offset MSB int16_t| Y Acceleration Offset LSB | Z Acceleration Offset MSB int16_t | Z Acceleration Offset LSB |
**Send Magnetometer Offset**|Send|Normal|0x19| X Magnetometer Offset MSB int16_t | X Magnetometer Offset LSB | Y Magnetometer Offset MSB int16_t| Y Magnetometer Offset LSB | Z Magnetometer Offset MSB int16_t | Z Magnetometer Offset LSB |
**Send Gyroscope Offset**|Send|Normal|0x1A| X Gyroscope Offset MSB int16_t | X Gyroscope Offset LSB | Y Gyroscope Offset MSB int16_t| Y Gyroscope Offset LSB | Z Gyroscope Offset MSB int16_t | Z Gyroscope Offset LSB |
**Send Radius Offset**|Send|Normal|0x1B| Acceleration Radius MSB int16_t | Acceleration Radius LSB | Magnetometer Radius MSB int16_t | Magnetometer Radius LSB |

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

