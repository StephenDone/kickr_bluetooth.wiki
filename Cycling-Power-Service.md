# Cycling Power Service

```
00001818-0000-1000-8000-00805f9b34fb                         Cycling Power
00002a63-0000-1000-8000-00805f9b34fb  ['notify']               Cycling Power Measurement
00002a65-0000-1000-8000-00805f9b34fb  ['read']                 Cycling Power Feature
00002a5d-0000-1000-8000-00805f9b34fb  ['read']                 Sensor Location
a026e005-0a7d-4ab3-97fa-f1500f9feb8b  ['write', 'indicate']    ### KICKR Cycling Power Extension
00002a66-0000-1000-8000-00805f9b34fb  ['write', 'indicate']    Cycling Power Control Point
```

All pretty standard stuff, apart from the extension characteristic, which provides some useful features.

For standard functionality, see [https://www.bluetooth.com/specifications/specs/cycling-power-profile-1-1/](https://www.bluetooth.com/specifications/specs/cycling-power-profile-1-1/)

All characteristics supported by the KICKR are detailed below:

## Cycling Power Feature

```00002a65-0000-1000-8000-00805f9b34fb  ['read']```

```
  Feature: data [0e 00] -> bitfield 0x000e -> 0000000000001110b
    0x00000002 Accumulated_Torque
    0x00000004 Wheel_Revolution_Data
    0x00000008 Crank_Revolution_Data
```

## Sensor Location

```00002a5d-0000-1000-8000-00805f9b34fb  ['read']```

```
Sensor Location: [00] -> 0x00 -> Other
```

## Cycling Power Measurement

```00002a63-0000-1000-8000-00805f9b34fb  ['notify']```

### Example Notification Data

```
[3c 00 00 00 40 a4 5a fc 00 00 98 89 e3 1f 22 61]
 3c 00                                            -> 0x003c                - Power Measurement Flags
       00 00                                      -> 0x0000                - Power
             40 a4                                -> 0xa440 / 32 = 1,314   - Acc. Torque
                   5a fc 00 00                    -> 0x0000fc5a = 64602    - Cumulative Wheel Revolutions
                               98 89              -> 0x8998 / 2048 = 17.2  - Last Wheel Event Time
                                     e3 1f        -> 0x1fe3 = 8163         - Cumulative Crank Revolutions
                                           22 61  -> 0x6122 / 1024 = 24.28 - Last Crank Event Time

Flags: ['Accumulated_torque_present', 'Accumulated_torque_source_crank_based', 'Wheel_revolution_data_present', 'Crank_revolution_data_present']
Power:0
AccumulatedTorque:1314.0
CumulativeWheelRevolutions:64602
LastWheelEventTime:17.20
CumulativeCrankRevolutions:8163
LastCrankEventTime:24.28
```

## Cycling Power Control Point

```00002a66-0000-1000-8000-00805f9b34fb  ['write', 'indicate']```

## Cycling Power Wahoo Extension

```a026e005-0a7d-4ab3-97fa-f1500f9feb8b  ['write', 'indicate']```