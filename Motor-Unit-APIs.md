These are functions that are used for assembling and parsing the Motor Unit Packets. Information on what these packets take in as parameters can be found [here](https://github.com/huskyroboticsteam/HindsightCAN/blob/master/CANMotorUnit.h)

## Mode
* AssembleModeSetPacket
* GetModeFromPacket

## PWM
* AssemblePWMDirSetPacket
* GetPWMFromPacket
* GetDirectionFromPacket

## PID
* AssemblePIDTargetSetPacket
* GetPIDTargetFromPacket
* AssemblePSetPacket
* GetPFromPacket
* AssembleISetPacket
* GetIFromPacket
* AssembleDSetPacket
* GetDFromPacket

## Initialize from Mode (Currently unused)
* AssembleInitializePacket
* GetInitModeFromPacket

## Limit Switch
* AssembleLimitSwitchAlertPacket
* GetLimStatusFromPacket

## Encoder
* AssembleEncoderPPJRSetPacket
* GetEncoderPPJRFromPacket
* AssembleMaxJointRevolutionPacket
* GetMaxJointRevolutionsFromPacket
* AssembleEncoderInitializePacket
* GetEncoderTypeFromPacket
* GetEncoderDirectionFromPacket
* GetEncoderZeroFromPacket