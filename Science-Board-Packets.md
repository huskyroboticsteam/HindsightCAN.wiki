These packets are made for the science board. Information on this page reflects CAN protocol version `v1.6.2` or later.
Packet Name|Direction|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---|---|
**Science Servo Set**|Receive|Normal|0x0D|Servo number|Servo setpoint in degrees|
**Science Cont. Servo Power Set**|Receive|Normal|0x0E|Servo number|Power `int8_t`|
**Motor Select**|Receive|Normal|0xFC|Motor Select Bits|
**Science Stepper Turn Angle**|Receive|Normal|0x0B|Stepper ID|Angle (+clockwise degrees) `int16_t`MSB|Angle LSB|Speed 'uint8_t'
**Science Stepper Turn Steps**|Receive|Normal|0x0A|Stepper ID|Steps (+clockwise) `int16_t`MSB| Steps LSB|Speed 'uint8_t'
## Motors
For controlling the motors, see the [Motor Unit Packets](https://github.com/huskyroboticsteam/HindsightCAN/wiki/Motor-Unit-Packets) page.

# Packet Details
Additional information of the packet

## Lazy Susan Position Set
This packet lets you set the position of the first cup (the cup closest to the funnel at startup) in the Lazy Susan. The position can be one of 12, starting with `0` at the funnel and continuing clockwise through `11`; even positions are under the holes in the divider and odd positions are in between holes. Notable positions are
Number|Position
---|---
0|Funnel
6|Microscope
10|Stir bar

## Science Servo Set
The servo set packet lets you select a servo and set its target position in degrees from 0-179 to the nearest degree. This could be expanded to a 16-bit value for more precision if it is found to be needed.

Continuous rotation servos are treated similarly to motors; the continuous servo set packet lets you select a servo and set its power from -100 to 100, where positive is clockwise.

Servo|Servo Type|Servo Constant|Defined value
---|---|---|---
Lazy Susan|Continuous|CAN_SCIENCE_SERVO_LAZY_SUSAN|0x0
Cup lids|Positional|CAN_SCIENCE_SERVO_LIDS|0x1
Microscope focus|Continuous|CAN_SCIENCE_SERVO_MICROSCOPE|0x2
Camera Pan|Continuous|CAN_SCIENCE_SERVO_CAMERA_PAN|0x3
Camera Tilt|Positional|CAN_SCIENCE_SERVO_CAMERA_TILT|0x4
Drill Cover|Positional|CAN_SCIENCE_SERVO_DRILL_COVER|0x5

## Science Steppers 
Stepper ID's indexed starting from 1. Each can be turned bidirectionally either by an angle or a number of steps. Speed must be set by packet, setting to '0' will use the default speed decided by firmware.

## Science Sensors
Querying the science sensors can be done using the normal telemetry mechanism, using one of the following constants for the telemetry type code:
Sensor|Sensor Constant|Defined value|
---|---|---|
Temperature sensor|CAN_SCIENCE_SENSOR_TEMPERATURE|0x16|
UV sensor|CAN_SCIENCE_SENSOR_UV|0x17|
Moisture sensor|CAN_SCIENCE_SENSOR_MOISTURE|0x18|


The science board should respond with a corresponding telemetry report (ID_TELEMETRY_REPORT) packet containing the sensor value within 100mS. Additionally, if the Telemetry Timing packet is sent to the science board, the board will automatically send *all* telemetry values at the frequency given in the packet, regardless of telemetry type code; if the period is `0`, periodic updates will be disabled.

## Science Sensor Report
The science board will use ID_TELEMETRY_REPORT to report requested sensor values and encoder values.
The data will be raw/unconverted values from the sensor, ADC or encoder. The telemetry type code indicates which sensor the report is for.

## Legacy (CAN protocol `v1.6.1`)
Packet Name|Direction|Priority|Packet ID|B1|B2|B3|B4|B5|B6|B7|
---|---|---|---|---|---|---|--|---|---|---|
**Science Lazy Susan Pos. Set**|Receive|Normal|0x0C|First cup pos. `uint8_t`|
**Science Servo Set**|Receive|Normal|0x0D|Servo number|Servo setpoint in degrees|
**Science Cont. Servo Power Set**|Receive|Normal|0x0E|Servo number|Power `int8_t`|
