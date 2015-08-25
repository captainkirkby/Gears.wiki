###0. Navigate to the Gears/mcu/ directory

###1. Set fuses on new board with usbtiny programmer
```
make fuse
```

Which is a makefile alias for the command

```
avrdude -c usbtiny -P usb -p atmega644 -U lfuse:w:0xe0:m -U hfuse:w:0xd0:m -U efuse:w:0xfc:m
```

Note: make sure the PROGRAMMER variable is set to usbtiny in line 31 of the Makefile

###2. Give board a 32 bit serial number in eeprom with usbtiny programmer
(0xDEADBEEF is example serial number)
```
./config.py 0xdeadbeef > config.srec
make serialNumber
rm config.srec
```

The middle command is a makefile alias for the command

```
avrdude -c usbtiny -P usb -p atmega644 -U eeprom:w:config.srec:s
```

###3. Burn the bootloader onto the board with usbtiny programmer

```
cd bootloader/
make clean
make
make flash
```

This may take some time... (took me ~2.5m)
After this has complete we are done with the usbtiny programmer and we can connect directly via USB and open a serial connection!

###4. Burn the main program on (or a test program)

```
cd Gears/mcu/
make clean
make
make flash
```

Note: Remember to reset the PROGRAMMER variable to bootloader
