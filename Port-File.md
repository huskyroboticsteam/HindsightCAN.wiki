The port file is used to help configure the device you are using to be compatible with the CAN library.

Port file template [here](https://github.com/huskyroboticsteam/HindsightCAN/blob/master/PortFiles/PortTemplate.c)

Details of expected behavior can be found in [port.h](https://github.com/huskyroboticsteam/HindsightCAN/blob/master/Port.h)

## Functions that need to be implemented for each port:
```C
void InitCAN(int deviceGroupInput, int deviceAddressInput);

int SendCANPacket(CANPacket *packetToSend);

int PollAndReceiveCANPacket(CANPacket *receivedPacket);

uint8_t getLocalDeviceSerial();

uint8_t getLocalDeviceGroup();

uint8_t getChipType();
```