Bluetooth standard UUIDs are all based around the Bluetooth Base UUID of `xxxxxxxx-0000-1000-8000-00805F9B34FB`.

In a similar way, the Wahoo UUIDs that I have seen so far have a base of `a026xxxx-0a7d-4ab3-97fa-f1500f9feb8b`.
This is anecdotal, but holds true for me so far.

## BLE Services

Note that in the table below, the names I have come up with for the Wahoo services are my own, since they are not documented, to my knowledge.

|Full Service UUID|Short UUID|Description|Notes|
|-|-|-|-|
|0000180a-0000-1000-8000-00805f9b34fb|Bluetooth 0x180A|[[Device Information Service]]|Manufacturer, firmware revision, hardware revision & serial number|
|0000181c-0000-1000-8000-00805f9b34fb|Bluetooth 0x181C|[[User Data Service]]|Just Rider Weight|
|00001826-0000-1000-8000-00805f9b34fb|Bluetooth 0x1826|[[Fitness Machine Service]]|Training status, FTMS feature, FTMS control point, FTMS status, indoor bike data, supported power range.
|00001818-0000-1000-8000-00805f9b34fb|Bluetooth 0x1818|[[Cycling Power Service]]|Cycling power feature, sensor location, cycling power measurement, cycling power control point. Also includes an additional, non-standard characteristic|
|a026ee0b-0a7d-4ab3-97fa-f1500f9feb8b|Wahoo 0xEE0B|[[Tilt Service]]|Physical Tilt of Bike|
|a026ee01-0a7d-4ab3-97fa-f1500f9feb8b|Wahoo 0xEE01|Possibly Firmware Update Service|Best left alone|
|a026ee0d-0a7d-4ab3-97fa-f1500f9feb8b|Wahoo 0xEE0D|[[KICKR Virtual Bike Service]]|Shifter buttons, groupset configuration and chosen gear.
||||
