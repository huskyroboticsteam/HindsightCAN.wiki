These are functions that are used for assembling and parsing the Motor Unit Packets. Information on what these packets take in as parameters can be found [here](https://github.com/huskyroboticsteam/HindsightCAN/blob/master/CANMotorUnit.h)

## Mode
|Function|Tested|
|---|---|
AssembleModeSetPacket|✔
GetModeFromPacket|✔

## PWM
|Function|Tested|
|---|---|
AssemblePWMDirSetPacket|✔
GetPWMFromPacket|✔
GetDirectionFromPacket|✔

## PID
|Function|Tested|
|---|---|
AssemblePIDTargetSetPacket|✔
GetPIDTargetFromPacket|✔
AssemblePSetPacket|✔
GetPFromPacket|✔
AssembleISetPacket|✔
GetIFromPacket|✔
AssembleDSetPacket|✔
GetDFromPacket|✔
AssembleMaxPIDPWMPacket|
GetMaxPIDPWMFromPacket|

## Initialize from Mode (Currently unused)
|Function|Tested|
|---|---|
AssembleInitializePacket
GetInitModeFromPacket

## Limit Switch
|Function|Tested|
|---|---|
AssembleLimitSwitchAlertPacket|✔
GetLimStatusFromPacket|✔

## Potentiometer
|Function|Tested|
|---|---|
AssemblePotHiSetPacket|
AssemblePotLoSetPacket|
GetPotInitADCFromPacket|
GetPotInitmDegFromPacket|


## Encoder
|Function|Tested|
|---|---|
AssembleEncoderPPJRSetPacket|✔
GetEncoderPPJRFromPacket|✔
AssembleMaxJointRevolutionPacket
GetMaxJointRevolutionsFromPacket
AssembleEncoderInitializePacket|?
GetEncoderTypeFromPacket|?
GetEncoderDirectionFromPacket|?
GetEncoderZeroFromPacket|?