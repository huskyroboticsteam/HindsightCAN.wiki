Port file template [here](https://github.com/huskyroboticsteam/HindsightCAN/blob/master/PortFiles/PortTemplate.c)

## Functions that need to be implemented for each port:
```C
void InitCAN(int deviceGroupInput, int deviceAddressInput);

int SendCANPacket(CANPacket *packetToSend);

int PollAndReceiveCANPacket(CANPacket *receivedPacket);

uint8_t getLocalDeviceSerial();

uint8_t getLocalDeviceGroup();

uint8_t getChipType();
```