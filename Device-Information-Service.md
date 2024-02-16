# Device Information Service

The device information service on the KICKR bike exposes four of the standard characteristics for this service.

```
0000180a-0000-1000-8000-00805f9b34fb            Device Information Service
00002a29-0000-1000-8000-00805f9b34fb  ['read']    Manufacturer Name String
00002a25-0000-1000-8000-00805f9b34fb  ['read']    Serial Number String
00002a27-0000-1000-8000-00805f9b34fb  ['read']    Hardware Revision String
00002a26-0000-1000-8000-00805f9b34fb  ['read']    Firmware Revision String
```

## Device Information Characteristics

All exposed characteristics return string data. Below is an example of the data returned...

```
DEVICE INFORMATION
  00002a29-0000-1000-8000-00805f9b34fb  Manufacturer Name String  Wahoo Fitness
  00002a25-0000-1000-8000-00805f9b34fb  Serial Number String      232600057
  00002a27-0000-1000-8000-00805f9b34fb  Hardware Revision String  6
  00002a26-0000-1000-8000-00805f9b34fb  Firmware Revision String  1.25.0
```