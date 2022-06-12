
<img src="https://github.com/bdring/FluidNC/wiki/images/ESP32-S3_DevKitC-1_pinlayout.jpg" width="900">

#### Documentation
 - [ESP32-S3-DevKitC-1 Product page](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/hw-reference/esp32s3/user-guide-devkitc-1.html)
 - [ESP32-S3-DevkitC-1 Schematic](https://dl.espressif.com/dl/SCH_ESP32-S3-DEVKITC-1_V1_20210312C.pdf)
 - [Module Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)

### Pins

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
 - **gpio.19** (See do not use section)
 - **gpio.20** (See do not use section)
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
 - **gpio.19** Used for native USB D-
 - **gpio.20** Used for native USB D+


### Strapping Pins

Typically these can be used, but you need to make sure they are not in the wrong state during boot.

 - **gpio.0** Boot Mode. Weak pullup during reset. (Boot Mode 0=Boot from Flash, 1=Download) 
 - **gpio.3** JTAG Mode. Weak pull down during reset. (JTAG Config)
 - **gpio.45** SPI voltage. Weak pull down during reset. (SPI Voltage 0=3.3v 1=1.8v)
 - **gpio.46** Boot mode. Weak pull down during reset. (Enabling/Disabling ROM Messages Print During Booting)