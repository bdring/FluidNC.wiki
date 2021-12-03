This page is not finished yet

### Chip Version

There are a lot of versions. We currently fully support the ESP32-WROOM-32E (PCB Ant) and ESP32-WROOM-32UE (External Antenna). These have 8Meg flash memory.

### Memory Sizes

There are a few different FLASH memory sizes. This memory must be partitioned into different sections for various uses. These are the areas we need

 - **Program space** This is where the program runs
 - **OTA Upload space** This is a section where an OTA (Over The Air) upload goes. This is used to upload a new version of the program via WiFi
 - **SPIFFS** This is SPI Flash File System space that is used dynamically. We use it to store the WebUI, config files, macros, and the $ menu settings.

Currently the partition is setup for 4Meg FLASH sizes. You can use larger FLASH size ESP32s, but the extra space is not used when you use our compiled firmware. If you compile yourself, you can make a partition that uses all the FLASH.

There is a recommended 16Meg partition here....(coming soon)

### CPU Speed

FluidNC is designed for the Dual Core 240MHz chips. Some older chips may be 160 MHz. These will not work.

### Dev Kits

Dev Kits are typically ESP32 modules on a breadboard friendly carrier with a USB/Serial chip. 

There are several types

[2x19 Pin ESP32-DevKitC](https://github.com/espressif/esp-idf/blob/master/docs/en/hw-reference/esp32/get-started-devkitc.rst)

<img src="https://github.com/bdring/FluidNC/wiki/images/esp32-devkitc-functional-overview.jpg" width="500">

2x15 Pin (Do It) Module

<img src="https://github.com/bdring/FluidNC/wiki/images/ESP-32_DoIt.jpg" width="500">

