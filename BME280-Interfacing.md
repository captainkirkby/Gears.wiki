## Notes on communicating with the BME280 using I2C

### I2C address
The 7 bit address 111011X is hardcoded but the X bit can be set or cleared by the hardware configuration.  For us, since the SDO pin is grounded (I2C uses a single half-duplex bus) the X bit is set to zero and the address is 1110110 or 0x76.

### Reading out a register
To read out a register we have to write the I2C address, and the register address to the bus first.  Then we can read however many consecutive memory locations we want.  Note that the address is shifted 1 bit to the left because the least significant bit is a read/write bit which is taken care of by the twiRead/Write function.
```
twiWrite(BME280_ADDRESS << 1, &regAddress, 1);
twiRead(BME280_ADDRESS << 1, data, len);
```

### Writing to a register
To write to a register we have to write the I2C address, the register address, and the data to put into the register.  This is done with a struct that contains register address and data.
```
BMP280CommandRequest cmd;
cmd.regAddress = regAddress;
cmd.command = data;
error = twiWrite(BME280_ADDRESS << 1, (uint8_t*)&cmd, 2);
```

### Reading chip ID
To read the chip ID just read out the register address 0xD0.  This chip ID should be hardcoded to 0x60.

### Reading uncompensated temperature
To read out the uncompensated temperature in forced mode, we need to follow a power on sequence.  For memory locations check the memory map in Table 18 of the data sheet.
 1. Power On
 2. Confirm Chip ID = 0x60
 3. Set oversampling to desired value (1X)
 4. Set filter to desired filtering value (off)
 5. Set mode to forced
 6. Wait a certain number of milliseconds (10ms)
 7. Read out temperature register

I'm not sure how to interpret the uncompensated temperature or if it is meaningful at all without the compensation equations.

### Wait time
The wait time is determined by the equation in Appendix 9.1 which is implemented in Python below.  Note that the t_oversampling, p_oversampling, and h_oversampling values are constrained to 0, 1, 2, 4, 8, and 16.

```
def waitTime(t_oversampling, p_oversampling, h_oversampling):
    time = 1.25
    if t_oversampling != 0:
        time += 2.3*t_oversampling
    if p_oversampling != 0:
        time += 2.3*p_oversampling + 0.575
    if h_oversampling != 0:
        time += 2.3*h_oversampling + 0.575
    return time
```

### Reading the compensated temperature
To read out the compensated temperature to 0.01°C, we need to alter the power on sequence a little to get the calibration data.
 1. Power On
 2. Confirm Chip ID = 0x60
 3. Get calibration data (adapted from [here](https://github.com/BoschSensortec/BME280_driver))
 4. Set oversampling to desired value (1X)
 5. Set filter to desired filtering value (off)
 6. Set mode to forced
 7. Wait a certain number of milliseconds (10ms)
 8. Read out temperature register
 9. Apply temperature compensation equations x1 and x2
 10. Sum x1 and x2 to get fine temperature
 11. Return temperature compensation equation x3

The compensation equations for temperature only are shown adapted into Python below.

```
def x1(u,t1,t2,t3):
    return  ((((u >> 3) - (t1 << 1)) * t2) >> 11)

def x2(u,t1,t2,t3):
    return  (((((u >> 4) - t1) * ((u >> 4) - t1)) >> 12) * t3 >> 14)

def x3(x1,x2):
    return (((x1 + x2) * 5) + 128) >> 8
```

To get the parameters u, t1, t2, and t3 from the bytes that come from the registers of the BME280, the python struct module is handy.  Remember to pad all the 2 byte values with zeros before converting (this matters for signed ones!)

```
                          11 11 22 22 33 33 UU UU UU UU 
Incoming on UART: <Buffer 6e 60 67 84 00 32 00 08 2c 60>
```
Where 1 is a t1 byte, 2 is a t2 byte, 3 is a t3 byte, and U is an uncompensated temperature byte
```
u =  struct.unpack('>I', "00082c60".decode('hex'))[0]
t1 =  struct.unpack('>I', "00006e60".decode('hex'))[0]
t2 =  struct.unpack('>I', "00006784".decode('hex'))[0]
t3 =  struct.unpack('>I', "00000032".decode('hex'))[0]
```

Humidity and Pressure are read out similarly following compensation equations of their own.  These are detailed in the [datasheet](http://ae-bst.resource.bosch.com/media/products/dokumente/bme280/BST-BME280_DS001-10.pdf) and implemented in the example [driver](https://github.com/BoschSensortec/BME280_driver)


Here is the pressure graph for going upstairs at 1X oversampling and downstairs at 16X oversampling
![screenshot](https://cloud.githubusercontent.com/assets/3489773/9701764/6d816ffe-53ef-11e5-82f5-c5ec6330c0fe.png)