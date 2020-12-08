These are functions that are used for assembling and parsing the Common Packets. Information on what these packets take in as parameters can be found [here](https://github.com/huskyroboticsteam/HindsightCAN/blob/master/CANCommon.h)

## Emergency 
|Function|Tested|
|---|---|
AssembleEmergencyStopPacket
AssembleGroupBroadcastingEmergencyStopPacket
AssembleBrodcastEmergencyStopPacket
GetEmergencyStopErrorCode

## Heartbeat (currently unused)
|Function|Tested|
|---|---|
GetTimeBetweenHeartbeatPacket
GetHeartbeatTimeStamp
AssembleHeartbeatPacket

## Failure Report
|Function|Tested|
|---|---|
AssembleFailReportPacket

## Override Protection
|Function|Tested|
|---|---|
AssembleOverrideProtectionPacket

## Chiptype
|Function|Tested|
|---|---|
AssembleChipTypePullPacket
AssembleChipTypeReportPacket
GetChipTypeFromPacket

## Telemetry
|Function|Tested|
|---|---|
AssembleTelemetryTimingPacket
GetTelemetryTimingFromPacket
AssembleTelemetryPullPacket
AssembleTelemetryReportPacket|✔|
DecodeTelemetryDataSigned
DecodeTelemetryDataUnsigned
DecodeTelemetryType

## RGB Data
|Function|Tested|
|---|---|
AssembleRGBColorPacket