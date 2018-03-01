# RJ45 connector reuse

|Pin |Color|Use|
|---|---|---|
|1|orange-white|1-wire, I2C & DHT data|
|2|orange|I2C clock|
|7|brown-white|select|
|8|brown|+1.8,3.3,5V|
|4,5|blue-white, blue|GND|

# Arduino nano and watchdog

Old nano bootloader does not work with Adafruit_SleepyDog. Optiboot works and can be uploaded using
```
avrdude -P /dev/ttyUSB0 -c avrisp2 -p m328p -U lfuse:w:0xff:m -U hfuse:w:0xda:m -U efuse:w:0x05:m
avrdude -P /dev/ttyUSB0 -c avrisp2 -p m328p -v -e -U flash:w:optiboot_atmega328.hex -U lock:w:0x0F:m
```
Also, I had to edit `arduino-1.8.5/hardware/arduino/avr/boards.txt` efuse -> 0xFD... Programming with Nano board and ATmega328p CPU.
