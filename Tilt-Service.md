# KICKR Tilt Service

The tilt service allows reading and notification of the physical tilt angle of the bike. The status of the lock button can be read, as well as the tilt angle range.

There are several project on GitHub that read back the physical tilt information from the KICKR bike. [kickrbike_display](https://github.com/jurzz/kickrbike_display) helped me get started. Thanks [jurrz](https://github.com/jurzz).


## KICKR Tilt Characteristic
A single characteristic handles all functions of this service...

a026e037-0a7d-4ab3-97fa-f1500f9feb8b - Wahoo 0xE037 - ['read', 'write-without-response', 'notify']