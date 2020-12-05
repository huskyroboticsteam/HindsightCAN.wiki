These are functions that are used for assembling and parsing the Common Packets. Information on what these packets take in as parameters can be found [here](https://github.com/huskyroboticsteam/HindsightCAN/blob/master/CANCommon.h)

## Emergency 
* AssembleEmergencyStopPacket
* AssembleGroupBroadcastingEmergencyStopPacket
* AssembleBrodcastEmergencyStopPacket
* GetEmergencyStopErrorCode

## Heartbeat (currently unused)
* GetTimeBetweenHeartbeatPacket
* GetHeartbeatTimeStamp
* AssembleHeartbeatPacket

## Failure Report
* AssembleFailReportPacket

## Override Protection
* AssembleOverrideProtectionPacket

## Chiptype
* AssembleChipTypePullPacket
* AssembleChipTypeReportPacket
* GetChipTypeFromPacket

## Telemetry
* AssembleTelemetryTimingPacket
* GetTelemetryTimingFromPacket
* AssembleTelemetryPullPacket
* AssembleTelemetryReportPacket
* DecodeTelemetryDataSigned
* DecodeTelemetryDataUnsigned
* DecodeTelemetryType

## RGB Data
* AssembleRGBColorPacket