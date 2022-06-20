### Overview

Fluidterm is a very simple serial terminal that makes it a little easier to interact with FluidNC during setup and configuring. It is not a gcode sender or meant to be a good interface to control the machine. It is included with the releases.

### Character Echo

Fluidterm automatically puts FluidNC into character echo mode when started or resetting with **CTRL+R**. This is essential to use the [advanced terminal mode](https://github.com/bdring/FluidNC/wiki/Serial-Terminals#advanced-terminal-mode) of FluidNC.

If you restart the controller using a method other than sending **CTRL+R**, like  the **$Bye** command, via a CPU reset button or after a crash, you will need to send a key to restart the echo. Otherwise you will not see the typed characters. The tab key works well for this.

When Fluidterm is closed the echo will turn off to return the feature to it's default state. You can also use CTRL+L to turn off the echo.

### Reseting the ESP32

Send **Ctrl+R** to reset the ESP32 using the control lines of the serial port. 

### Uploading Files (Using XModem)

You can upload files to the local file system or the SD card.

- Send Ctrl+U to start the process.
- Select the file you want to upload.
- Enter the filename you want it saved as. 
  - If you just press enter it will use the same filename and save it to the local file system
  - If you prefix it with **/sd/**, like **/sd/foo.txt**, it will save to the SD card.

### Quitting

Send **Ctrl+Q** to quit 
