
<img src="https://github.com/bdring/FluidNC/wiki/images/ESP32-S3-pinout.png" width="900">

 - [Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)

 - **gpio.0** See strapping pins below
 - **gpio.1**
 - **gpio.2**
 - **gpio.3**
 - **gpio.4**
 - **gpio.5**
 - **gpio.6**
 - **gpio.7**
 - **gpio.8**
 - **gpio.9**
 - **gpio.10**
 - **gpio.11**
 - **gpio.12**
 - **gpio.13**
 - **gpio.14**
 - **gpio.15**
 - **gpio.16**
 - **gpio.17**
 - **gpio.18**
 - **gpio.19**
 - **gpio.20**
 - **gpio.21**
 - **gpio.35**
 - **gpio.36**
 - **gpio.37**
 - **gpio.39**
 - **gpio.39**
 - **gpio.40**
 - **gpio.41**
 - **gpio.42**
 - **gpio.43** (See do not use section)
 - **gpio.44** (See do not use section)
 - **gpio.45** (See strapping pins below)
 - **gpio.48** (See strapping pins below)

### Do Not Use (generally)

 - **gpio.43** Used for USB/Serial U0TXD
 - **gpio.44** Used for USB Serial U0RXD

### Strapping Pins

Typically these can be used, but you need to make sure they are not in the wrong state during boot.

 - **gpio.0** Boot Mode. Weak pullup during reset. 0=Boot from Flash, 1=Download 
 - **gpio.3** JTAG Mode. Weak pull down during reset.
 - **gpio.45** SPI voltage. Weak pull down during reset. 0=3.3v 1=1.8v
 - **gpio.46** Boot mode. Weak pull down during reset.