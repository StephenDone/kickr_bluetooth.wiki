# KICKR Virtual Bike Service

The KICKR Virtual Bike Service is an entirely custom service from Wahoo. It controls the groupset configuration. It also reads the current virtual gear, as well as all 12 buttons on the shifters.

There are three custom characteristics within the service:

```
a026ee0d-0a7d-4ab3-97fa-f1500f9feb8b                                        KICKR Virtual Bike
a026e039-0a7d-4ab3-97fa-f1500f9feb8b  ['write-without-response', 'notify']    KICKR Groupset
a026e03a-0a7d-4ab3-97fa-f1500f9feb8b  ['notify']                              KICKR Chosen Gear
a026e03c-0a7d-4ab3-97fa-f1500f9feb8b  ['notify']                              KICKR Buttons
```

## KICKR Groupset Characteristic

This characteristic configures the virtual groupset. Options include Di2/etap, number of chainrings and tooth count, cassette size and tooth count, left/right to front/rear brake configuration.

### Writing the Chainring Configuration

|Command|Data|Notes|
|-|-|-|
|`02 83  00`|`XX YY ZZ`|Di2 / Mechanical|
|`02 83  01`|`XX YY ZZ`|Di2 Synchro|
|`02 83  02`|`XX YY ZZ`|SRAM eTap|
|`02 83  03`|`XX YY ZZ`|SRAM Mechanical|
|`02 83  04`|`XX YY ZZ`|Campagnolo|

`XX YY ZZ` are the chainring tooth counts.

If there is a single chainring, then the values are `XX 00 00`.

If there are two chainrings, then the values are `XX YY 00`.

I.E. The command must always be 6 bytes. If there are fewer than 3 chainrings, then the command is padded with 0x00 bytes.

#### Example Chainring Configurations

|Command / Data|Notes|
|-|-|
|`02 83  00  22 32 00` | 2x 34/50 Di2 or mechanical |
|`02 83  01  22 32 00` | 2x 34/50 Di2 Synchro |
|`02 83  02  16 27 00` | 2x 22/39 SRAM eTap |
|`02 83  03  22 32 00` | 2x 34/50 SRAM Mechanical |
|`02 83  04  22 32 00` | 2x 34/50 Campagnolo |
|`02 83  04  2a 00 00` | 1x 42 Campagnolo |
|`02 83  04  1e 27 32` | 3x 30/39/50 Campagnolo - a triple |

#### Example Chainring Write Notifications

Writing the following chainring configuration...

`   02    83  02  16 27 00`  22/39 SRAM eTap

...yields the following two notifications as a response...

`fe 02 01 83  02  16 27 00`

`fd 02 00 ff ff`


### Writing the Cassette Configuration

The cassette configuration can contain up to 13 gears. If the desired configuration has less than 13 gears, the remaining fields must be filled with zeroes, to pad the write out to the same length.

|Command|Data|Notes|
|-|-|-|
|`02 84`|`AA BB CC DD EE FF GG HH II JJ KK LL MM`|AA to MM are the gears|
|Examples|
|`02 84`|`17 16 15 14 13 12 11 10 0f 0e 0d 0c 0b`|A 23-11, 13-speed cassette|
|`02 84`|`1b 18 15 13 11 0f 0e 0d 0c 00 00 00 00`|A 27-12, 9-speed cassette|

### Example Cassette Write Notifications

|Operation|Command|Data|
|-|-|-|
|Write |`   02    84` | `17 16 15 14 13 12 11 10 0f 0e 0d 0c 0b` |
|Notify|`fe 02 01 84` | `17 16 15 14 13 12 11 10 0f 0e 0d 0c 0b` |
||
|Write |`   02    84` | `1b 18 15 13 11 0f 0e 0d 0c 00 00 00 00` |
|Notify|`fe 02 01 84` | `1b 18 15 13 11 0f 0e 0d 0c 00 00 00 00` |

### Writing the Braking Configuration

This just determines which lever brakes the front brake, and which brakes the rear.

|Operation|Command/Data|Notes|
|-|-|-|
|Write |`   02    00`|Front Brake on Right|
|Notify|`fe 02 01 00`|
||
|Write |`   02    80`|Front Brake on Left |
|Notify|`fe 02 01 80`|

### To Do
```
Send    03
Recv fe 03 01 00 01 ff
```

## KICKR Chosen Gear Characteristic

This characteristic reads the current virtual gear selected by the rider.

## KICKR Buttons Characteristic

This characteristic reads the shifter buttons.
