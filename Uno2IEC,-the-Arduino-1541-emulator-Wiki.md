### Welcome to the uno2iec wiki!
The uno2iec project is a 1541 IEC interface emulator using the Arduino Uno as the direct IEC interfacing link between the CBM (C64, C128, PET, Plus4) and a regular PC. The PC may be a Windows, Linux or MAC host machine. Even the Raspberry PI can be used as the host machine, in fact the project was developed with the
CBM-->Arduino-->Raspberry Pi setup.
The Uno2IEC is **not** a true emulator in the sense emulating the CPU (6510), RAM, ROM and other peripheral circuits in the 1541. It _only acts_ on direct signals on the IEC hardware interface.

The Uno2IEC has a Qt-based host side application that manages all the mounting and file handling of the D64, T64 and M2I images towards the arduino. The application also provides configuration (arduino pin configuration, com port, baudrate, image location etc.), persistency and logging feature for the Arduino.

Any harddisk, USB stick, SD card memory or network share can be used as file serving to the CBM. This means, you can even let the CBM stream its data directly from a network share or server in your local area network! It still thinks it is talking to a regular Commodore 1541 diskdrive.
### Building and flashing the Arduino code.

### Building and running the PC host side Qt Application

### Constructing the IEC Cable between the Arduino and PC Host
Connect _at least_ ATN, CLOCK, DATA and GND pin to the IEC bus on the CBM. The Reset and SRQIN (latter one is unused on the C64) are optional to wire. I used an old floppy ribbon cable and stripped off unneeded wires. The I used breadboard jumper cables to fit the ardunio. Sadly enough I used the wrong gender on the breadboard wires so I made a little ugly solution with soldering some breakaway headers where I could connect the jumper wires.

![The arduino IEC cable. Blue is GND.](http://wadefalk.se/lars/image_share/the_cable.jpg)

In the picture below the cable is connected the blue pin is the ground.
![The arduino IEC cable connected. Blue is GND.](http://wadefalk.se/lars/image_share/arduino_connected.jpg)