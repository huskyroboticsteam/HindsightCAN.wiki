Q: Where is the source code for the Motor Units?
---
A: There are two diffrent motor units, one is using the 8bit AVR and the other is a PSoC 4. 
* PSoC Motor Unit: https://github.com/huskyroboticsteam/Motor-Unit-Firmware-A-2019-2020/tree/master/Motor%20Unit/MotorFirmware
* AVR Motor Unit: https://github.com/huskyroboticsteam/Motor-Unit-Firmware-AVR-2020

Q: Why is encoder data 0 When the joint is moving?
---
A: Before reading the Encoder Data the Pulse Per Joint Revolution (PPJR) value must be sent to the motor board. This is because PPJR instantiates to 0 and the math to convert encoder ticks to degrees end up becoming 0.

Q: Why am I getting 4x more ticks per rotation?
---
A: The motor units are able to sample at 4x resolution based on the A and B pulse from the encoder. As a result, we are able to get 4x the resolution.

Q: Why is PID mode not doing anything?
---
In order to use PID the following values must be initialize on the Motor Unit (sent from the controller/base computer):
* Position Constant
* Integral Constant
* Derivative Constant
* Pulse Per Joint Revolution

If these values are not set the motors will not move.

Q: Why does the motor stop on its own in PWM mode?
---
After sending a PWM Packet. The motor units will time out if another packet isn't sent within a second. This is a safety feature to avoid motor keeps running after losing connection or control.