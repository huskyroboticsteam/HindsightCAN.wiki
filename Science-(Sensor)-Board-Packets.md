These packets are made for the science board.


Packet Name|Direction|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---|---|
**Science Motor Control**|Receive|Normal|0x03|PWM/direction value|Motor ID|
**Science Servo Set**|Receive|Normal|0x0D|Servo number|Servo setpoint in degrees|
**Science Servo Cont.|Receive|Normal|0x0E|Servo number|Speed (0-100%)|Direction (0 - clockwise, 1 counter clockwise)
**Science Sensor Pull**|Receive|Normal|0xF5|Telemetry type code|
**Science Sensor Report**|Send|Normal|0xF6|Telemetry type code|data byte|data byte|data byte|data byte|
**RGB LED Color**|Receive|Normal|0xF7|RED|GREEN|BLUE|LED num|

# Packet Details
Additional information of the packet

## Science Motor Control
The motor control packet borrows from the motor board packet type but incorporates an additional byte to specify which motor. The motors are indexed starting at *0*

## Science Servo Set
The servo set packet lets you select a servo and set its target position in degrees from 0-179 to the nearest degree. This could be expanded to a 16-bit value for more precision if it is found to be needed.
The servos are indexed starting at *0*

## Science Sensor Pull
This packet type allows querying the science sensors using one of the following constants for the telemetry type code:
Sensor|Sensor Constant|Defined value|
---|---|---|
Motor 1 encoder count|PACKET_TELEMETRY_MOTOR1_ENC|0x0F|
Motor 2 encoder count|PACKET_TELEMETRY_MOTOR1_ENC|0x10|
Motor 3 encoder count|PACKET_TELEMETRY_MOTOR1_ENC|0x11|
Motor 4 encoder count|PACKET_TELEMETRY_MOTOR1_ENC|0x12|
Gas sensor|CAN_SCIENCE_SENSOR_GAS|0x13|
UV sensor|CAN_SCIENCE_SENSOR_UV|0x14|
Air quality sensor|CAN_SCIENCE_SENSOR_AIR_QUALITY|0x15|
Moisture sensor|CAN_SCIENCE_SENSOR_MOISTURE|0x16|

The science board should respond with a corresponding science sensor report (ID_TELEMETRY_REPORT) packet containing the sensor value within 100mS.

## Science Sensor Report
The science board will use ID_TELEMETRY_REPORT to report requested sensor values and encoder values.
The data will be raw/unconverted values from the sensor, ADC or encoder. The telemetry type code indicates which sensor the report is for.
