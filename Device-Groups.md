


Device Group|Device Group ID|Device Members
|---|---|---|
Broadcast|0b0000 = 0x0|All
Reserved|0b0001 = 0x1|Future expansion (priority)
Master/Jetson|0b0010 = 0x2|Jetson / Primary CPU
Power|0b0011 = 0x3|Peripheral Power Distro, Arm Power Distro, Battery Management
Motor Controllers|0b0100 = 0x4|Motor Units, (future Brushless controllers)
Telemetry Boards|0b0101 = 0x5|Science Sensor, Temperature Monitor, Localization, IMU
GPIO Boards|0b0110 = 0x6|GPIO Boards / Expansions
Science Board|0b0111 = 0x7|Science Board

Note: A group code with 0x11XX cannot have packets containing sender serial Information