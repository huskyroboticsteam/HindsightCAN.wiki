# CAN Packets

These packets are made for the IMU Board and all similar sensor boards.


Packet Name|Direction|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---|---|
**Read Data**|Receive|Normal|0x01| Data Type uint8_t |
**Send Data**|Send|Normal|0x02| Data MSB int32_t | ---> | ---> | Data LSB int32_t |
**Read Operation Mode**|Receive|Normal|0x11|
**Write Operation Mode**|Receive|Normal|0x12| Operation Mode uint8_t |
**Send Operation Mode**|Send|Normal|0x13| Operation Mode uint8_t |
**Query Calibration Status**|Receive|Normal|0x14|
**Send Calibration Status**|Send|Normal|0x15| Calibration Status uint8_t |
**Read Accelerometer Offset**|Receive|Normal|0x21| 
**Read Magnetometer Offset**|Receive|Normal|0x22|
**Read Gyroscope Offset**|Receive|Normal|0x23|
**Read Radius Offset**|Receive|Normal|0x24|
**Write Accelerometer Offset**|Receive|Normal|0x25| X Acceleration Offset MSB int16_t | X Acceleration Offset LSB | Y Acceleration Offset MSB int16_t| Y Acceleration Offset LSB | Z Acceleration Offset MSB int16_t | Z Acceleration Offset LSB |
**Write Magnetometer Offset**|Receive|Normal|0x26| X Magnetometer Offset MSB int16_t | X Magnetometer Offset LSB | Y Magnetometer Offset MSB int16_t| Y Magnetometer Offset LSB | Z Magnetometer Offset MSB int16_t | Z Magnetometer Offset LSB |
**Write Gyroscope Offset**|Receive|Normal|0x27| X Gyroscope Offset MSB int16_t | X Gyroscope Offset LSB | Y Gyroscope Offset MSB int16_t| Y Gyroscope Offset LSB | Z Gyroscope Offset MSB int16_t | Z Gyroscope Offset LSB |
**Write Radius Offset**|Receive|Normal|0x28| Acceleration Radius MSB int16_t | Acceleration Radius LSB | Magnetometer Radius MSB int16_t | Magnetometer Radius LSB |
**Send Accelerometer Offset**|Send|Normal|0x29| X Acceleration Offset MSB int16_t | X Acceleration Offset LSB | Y Acceleration Offset MSB int16_t| Y Acceleration Offset LSB | Z Acceleration Offset MSB int16_t | Z Acceleration Offset LSB |
**Send Magnetometer Offset**|Send|Normal|0x2A| X Magnetometer Offset MSB int16_t | X Magnetometer Offset LSB | Y Magnetometer Offset MSB int16_t| Y Magnetometer Offset LSB | Z Magnetometer Offset MSB int16_t | Z Magnetometer Offset LSB |
**Send Gyroscope Offset**|Send|Normal|0x2B| X Gyroscope Offset MSB int16_t | X Gyroscope Offset LSB | Y Gyroscope Offset MSB int16_t| Y Gyroscope Offset LSB | Z Gyroscope Offset MSB int16_t | Z Gyroscope Offset LSB |
**Send Radius Offset**|Send|Normal|0x2C| Acceleration Radius MSB int16_t | Acceleration Radius LSB | Magnetometer Radius MSB int16_t | Magnetometer Radius LSB |

# Packet Details
Additional information of the packet

## Read Data
This packet is sent from the Jetson to the GPS IMU board to request data. It takes a uint8_t representing the data type as below:

Data Type | Defined Constant | Numerical Value
----- | ----- | ----- 
Angular Position | ANG_POS | 0x04
Latitude | GPS_LAT | 0x05
Longitude | GPS_LON | 0x06
X Acceleration | ACCEL_X | 0x08
Y Acceleration | ACCEL_Y | 0x09
Z Acceleration | ACCEL_Z | 0x0A
X Gyroscope | GYRO_X | 0x0B
Y Gyroscope | GYRO_Y | 0x0C
Z Gyroscope | GYRO_Z | 0x0D
W Quaternion | QUAT_W | 0x12
X Quaternion | QUAT_X | 0x13
Y Quaternion | QUAT_Y | 0x14
Z Quaternion | QUAT_Z | 0x15

## Send Data
This packet is sent from the GPS IMU board to the Jetson. It carries an int32_t representing the data requested.

## Read Operation Mode
This packet is sent from the Jetson to the GPS IMU board to ask for the current operation mode.

## Write Operation Mode
This packet is sent from the Jetson to the GPS IMU board to set the IMU operation mode. It takes in a single uint8_t representing the new operation mode of the IMU. The operation modes are defined as below:

## Send Operation Mode
This packet is sent from the GPS IMU board to the Jetson to report the current operation mode in a single uint8_t.

## Query Calibration Status
This packet is sent from the Jetson to the GPS IMU board to get the calibration status of the IMU.


## Send Calibration Status
This packet is sent from the GPS IMU board to the Jetson to report the calibration status of the IMU in a single uint8_t

## Read Accelerometer Offset
This packet is sent from the Jetson to the GPS IMU board to get the accelerometer x, y, z offsets.

## Read Magnetometer Offset
This packet is sent from the Jetson to the GPS IMU board to get the magnetometer x, y, z offsets.

## Read Gyroscope Offset
This packet is sent from the Jetson to the GPS IMU board to get the gyroscope x, y, z offsets.

## Read Radius Offset (Radius offsets can be read but not set)
This packet is sent from the Jetson to the GPS IMU board to get the radius offsets for the accelerometer and magnetometer.

## Write Accelerometer Offset
This packet is sent from the Jetson to the GPS IMU board to set the accelerometer x, y, z offsets. It accepts three int16_t values, representing the x offset, y offset, and z offset with MSB representation. 

## Write Magnetometer Offset
This packet is sent from the Jetson to the GPS IMU board to set the magnetometer x, y, z offsets. It accepts three int16_t values, representing the x offset, y offset, and z offset with MSB representation. 

## Write Gyroscope Offset
This packet is sent from the Jetson to the GPS IMU board to set the gyroscope x, y, z offsets. It accepts three int16_t values, representing the x offset, y offset, and z offset with MSB representation. 

## Write Radius Offset (The radius offset setting function doesn't currently work)
This packet is sent from the Jetson to the GPS IMU board to set the radius offsets for the accelerometer and magnetometer. It accepts two int16_t values, representing the accelerometer offset and the magnetometer offset with MSB representation. 

## Send Accelerometer Offset
This packet is sent from the GPS IMU board to the Jetson to report the accelerometer x, y, z offsets. It sends three int16_t values, representing the x offset, y offset, and z offset with MSB representation.

## Send Magnetometer Offset
This packet is sent from the GPS IMU board to the Jetson to report the magnetometer x, y, z offsets. It sends three int16_t values, representing the x offset, y offset, and z offset with MSB representation.

## Send Gyroscope Offset
This packet is sent from the GPS IMU board to the Jetson to report the gyroscope x, y, z offsets. It sends three int16_t values, representing the x offset, y offset, and z offset with MSB representation.

## Send Radius Offset (Radius offsets can be read but not set)
This packet is sent from the GPS IMU board to the jetson to report the radius offsets for the accelerometer and magnetometer. It sends two int16_t values, representing the accelerometer offset and the magnetometer offset with MSB representation. 

