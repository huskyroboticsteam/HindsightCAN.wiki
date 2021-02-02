The science board uses a combination of its own specialized APIs and some APIs from the common and motor board section of the library.

`void AssembleScienceMotorControlPacket(CANPacket *packetToAssemble,`
	`uint8_t targetGroup,`
	`uint8_t targetSerial,`
	`uint8_t motor,`
	`int16_t PWMSet)`

Assembles a packet to control a motor on the science board.

Tested ✔

Parameters:

packetToAssemble -> output parameter to the packet to be populated

targetGroup -> the target CAN ID group number (you probably want DEVICE_GROUP_SCIENCE)

targetSerial -> the target serial number of the board

motor -> the number of the motor to control. Index starting at 0 so "motor 1" on the board is numeric 0.

PWMSet -> the signed PWM value to set the indicated motor to. Positive values for forward and negative values for reverse.

!! Currently, the science API expects the motor to be 10 bits (-1023 -- +1023) but this should probably be fixed to be consistent with the 16-bit values used by the motor boards !!

---

`void AssembleScienceSensorPullPacket(CANPacket *packetToAssemble,`
	`uint8_t targetGroup,`
	`uint8_t targetSerial,`
	`uint8_t sensorCode)`

Assembles a packet to pull sensor data from the science board. The science board should return a ID_TELEMETRY_REPORT (normally within 100mS) with the value of the requested sensor. Use DecodeTelemetryType/DecodeTelemetryDataSigned/DecodeTelemetryDataUnsigned from CANCommon to extract the returned packet data.

Tested ✔

Parameters:

packetToAssemble -> output parameter to the packet to be populated

targetGroup -> the target CAN ID group number (you probably want DEVICE_GROUP_SCIENCE)

targetSerial -> the target serial number of the board.

sensorCode -> the type of sensor data to request. It can be one of the following types:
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

---

