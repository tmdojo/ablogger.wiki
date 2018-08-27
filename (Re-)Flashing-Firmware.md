The A/B logger is Arduino compatible and the firmware is open sourced.
It is based on Adafruit Adafruit Feather M0 Express. Thus you can follow well written instructions from Adafruit.

## Install Arduino IDE and configure Additional Boards Manager URLs

Follow instructions at:

https://learn.adafruit.com/adafruit-feather-m0-express-designed-for-circuit-python-circuitpython/arduino-ide-setup

## Install Arduino SAMD Boards and Adafruit SAMD

Follow instructions at:

https://learn.adafruit.com/adafruit-feather-m0-express-designed-for-circuit-python-circuitpython/using-with-arduino-ide

## Manually bootloading

As A/B logger is in sleep mode most of the time, you would need to manually force the microcontroller to be in bootloader mode.

Click the RST button twice (like a double-click) to get back into the bootloader.
The red LED will pulse, so you know that its in bootloader mode.

## Download code

Download or clone code from
https://github.com/tmdojo/ablogger.git

ablogger.ino is the firmware sketch.

## Install required libraries

From menu Sketch -> Include library -> Manage Libraries...

* Search for "RTClib" and install "RTClib by Adafruit"
* Search for "RTCZero" and install "RTCZero by Arduino"
* Search for "SD" and update "SD by Arduino, Sparkfun" to the latest

## Flash

Open ablogger.ino in Arduino IDE.
From Tools -> Board:, choose "Adafruit Feather M0 Express".
From Tools -> Port, choose appropriate port number.

Make sure the device is in bootloader mode (Double-click Reset button and red LED is pulsing.)
Press '1' button on the device and keep pressing until upload is completed so that RTC is updated.

Now you can select Sketch -> Upload

It should compile the new firmware and flash the device.
Note that RTC on A/B logger is set to PC's time at time of compilation.
Note that you mush press&hold '1' button until upload is completed.
