The current implementation of this port file can be found [here](https://github.com/huskyroboticsteam/HindsightCAN/blob/master/PortFiles/PortAT90CANxxx.c)

|Function|Tested|
|---|---|
InitCAN|✔
SendCANPacket|✔
PollAndReceiveCANPacket|✔
getLocalDeviceSerial|✔
getChipType|✔

## Current Implementation as of 12/7/2020
This version of the Port uses a hardware FIFO (First In First Out) buffer. The chip hardware has 15 MOb (message object blocks). It is currently configured to have 1 dedicated to receieve all-device broadcasts, 2 dedicated to receiving group broadcasts, 2 dedicated for device specific messages. The remaining 10 are used for transmit buffers.
