## Contructing CAN packet
|Function|Tested|
|---|---|
ConstructCANID|✔|
ConstructCANPacket|✔|
WriteSenderSerialAndPacketID|✔|
WritePacketIDOnly|✔|

## Assembling data larger than a Byte
|Function|Tested|
|---|---|
PackIntIntoDataMSBFirst|✔|
PackShortIntoDataMSBFirst|✔|
DecodeBytesToIntMSBFirst|✔|

## Parse Data
|Function|Tested|
|---|---|
GetPacketPriority
GetDeviceSerialNumber
GetSenderDeviceSerialNumber
GetDeviceGroupCode
GetSenderDeviceGroupCode
GetPacketID

## Tests
|Function|Tested|
|---|---|
TargetsDevice
PacketIsInGroup
SenderPacketIsInGroup
SenderPacketIsOfDevice
PacketIsOfID

