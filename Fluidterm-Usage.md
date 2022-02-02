...a work in progress

### Overview

Fluidterm is a very simple serial terminal that makes it a little easier to interact with FluidNC during setup and configuring. It is not a gcode sender or meant to be a good interface to control the machine.

### Reseting the ESP32

Send Ctrl+R to reset the ESP32 using the control lines of the serial port. 

### Uploading Files (Using XModem)

You can upload files to the local file system or the SD card.

- Send Ctrl+U to start the process.
- Select the file you want to upload.
- Enter the filename you want it saved as. 
  - If you just press enter it will use the same filename and save it to the local file system
  - If you prefix it with **/sd/**, like **/sd/foo.txt**, it will save to the SD card.

### Quitting

Send Ctrl+] to quit 
