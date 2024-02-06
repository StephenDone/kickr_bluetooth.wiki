# KICKR Tilt Service

The tilt service allows reading and notification of the physical tilt angle of the bike. The status of the lock button can be read, as well as the tilt angle range. There are other functions that I don't understand yet. If you've worked them out, please let me know!

There are several project on GitHub that read back the physical tilt information from the KICKR bike. [kickrbike_display](https://github.com/jurzz/kickrbike_display) helped me get started. Thanks [jurrz](https://github.com/jurzz).

## Data Formats

Unless otherwise specified, all data is shown in hexadecimal.

### Tilt Angles
These are represented by a little-endian 16-bit signed integer. Divide the integer by 100 for the angle in degrees.
Examples:
- 24 FA -> FA24 == -1500 dec -> -1500 / 100 == -15°
- CF 07 -> 07CF ==  1999 dec ->  1999 / 100 == 19.99°

## KICKR Tilt Characteristic
A single characteristic handles all functions of this service...

a026e037-0a7d-4ab3-97fa-f1500f9feb8b - Wahoo 0xE037 - ['read', 'write-without-response', 'notify']

### Read Requests
Read requests appear to return the last notify response. I don't think this is very useful.

### Notifications

#### Proper Notifications

These are sent when something about the Tilt changes.

These notifications tend to begin with `FD`, regardless of whether the tilt is locked or unlocked.

|Notification|Notes|
|-|-|
|`FD 33` `00`|Tilt Unlocked|
|`FD 33` `01`|Tilt Locked|
|`FD 34` `B1 FE`|Tilt angle <br/> -3.35° in this case


#### Write Requests, followed by Notifications - 'read' functions

To perform useful operations with the characteristics, you must write your request. The bike will then respond with a notification containing the response.

Bear in mind that the result of the write is return asynchronously by a notification, and that these may not arrive immediately or in the same order.
So that the (notify) response can be associated with the (write) request, each response begins with a 3 byte header that contains the request ID.

These notifications tend to begin with FD (1111 1101b) or FE (1111 1110b).
- FD signifies that tilt is unlocked.
- FE signifies that tilt is locked.

|Write Command <br/> Hex Data|Notification Response <br/> Example Hex Data|Notes|
|-|-|-|
|`01`|`FE 01 04` `00 00`||
|`03`|`FE 03 04` `00 00`||
|`0B`|`FE 0B 02`||
|`0C`|`0D 00 00` `01 FA 01`||
|`0E 02`|`FE 0E 02`||
|`32`|`FE 32 02`||
|`33`|`FE 33 02`||
|`3D 02 CE 04`|`FE 3D 02`||
|`5D`|`FE 5D 02`||
|`5E`|`FE 5E 02`||
|`65`|`FE 65 01` `00 00`||
|`67`|`FE 67 01` `01`|Read Tilt Lock Switch <br/> `01` Locked <br/> `00` Unlocked|
|`68`|`FE 68 01` `A1 FF`|Read Tilt Angle <br/> `A1 FF` -> `FFA1` = 0.95°|
|`69`|`FE 69 01` `24 FA` `CF 07`|Read Tilt Angle Limits <br/> `24 FA` -> `FA24` / 100 = -15° <br/> `CF 07` -> `07CF` / 100 = 19.99°|
|`6A 00 00`|`FE 6A 01` `00 00`||
|`6B`|`FE 6B 01` `00 00`||

Please help improve this document. If you can fill in some blanks, that would be great. Also, if you spot any errors or omissions, please let me know.

