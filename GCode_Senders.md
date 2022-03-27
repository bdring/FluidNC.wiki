# Grbl GCode Senders

FluidNC is designed to have basic compatibility with Grbl senders using the USB/Serial connection. The compatibility is focused on running your machine and sending gcode.

It is not compatible with Grbl on how you set up parameters and options. FluidNC has a vastly more flexible and comprehensive system. The Grbl $$ settings and compile time options were far too limiting, so we created the config file system.

Most senders typically want to know when a successful serial port connection to the firmware has been established. This is typically done by looking for a specific message at startup. This message identifies the firmware and revision. Typically Grbl will reboot as soon as the connection is made and send the message as soon as the boot has completed. The message typically looks like this with your actual revision shown.

```
Grbl 3.4 [FluidNC v3.4.2 (wifi) '$' for help]
```

We do not want any connection to arbitrarily reboot the firmware. This means some senders will not see the message. most controllers or ESP32 module will have a manual reset button.

If you have issues or questions about these, please consider contacting those developers before contacting us.

## GCode senders

Below are some links to some gcode senders. They have not all been tested with FluidNC. If you want to add one to this list, let us know.

## Universal GCode Sender (aka UGS)

<img src="https://github.com/bdring/FluidNC/wiki/images/senders/ugs.png" width="500">

[Website](https://winder.github.io/ugs_website/)

## LaserGRBL

<img src="https://github.com/bdring/FluidNC/wiki/images/senders/lasergrbl.jpg" width="500">

* [Website](https://lasergrbl.com/)

## LaserWeb4

<img src="https://github.com/bdring/FluidNC/wiki/images/senders/LaserWebDec2016.png" width="600">

* [Github](https://github.com/LaserWeb/LaserWeb4)
* [Website](https://cncpro.yurl.ch/)

## Candle

<img src="https://github.com/Denvi/Candle/raw/master/screenshots/screenshot_heightmap_original.png" width="600">

* [Website](https://github.com/Denvi/Candle)

## CNCJS

After connecting, click the reset button to sync Grbl_ESP32 and CNCJS

<img src="https://cloud.githubusercontent.com/assets/447801/24392019/aa2d725e-13c4-11e7-9538-fd5f746a2130.png" width="600">

* [Website](https://cnc.js.org/) 

## Grbl-Plotter

<img src="https://github.com/svenhb/GRBL-Plotter/raw/master/doc/GRBLPlotter_GUI.png" width="400">

* [Website](https://github.com/svenhb/GRBL-Plotter)

## LightBurn (Lasers)

<img src="http://www.buildlog.net/blog/wp-content/uploads/2021/01/lightburn.png" width="600">

* [Website](https://lightburnsoftware.com/)

## EstlCAM

* [Website](https://www.estlcam.de/)

## Source Rabbit Gcode Sender

* [Website](https://www.sourcerabbit.com/Shop/pr-i-91-t-focus-cnc-control-software.htm)

## bCNC

<img src="https://github.com/bdring/FluidNC/wiki/images/senders/bCNC.png" width="600">

- [Website](https://github.com/vlachoudis/bCNC)

## Chilipeppr

<img src="https://github.com/bdring/Grbl_Esp32/wiki/images/chilipeppr.jpg" width="600">

- [Website](http://chilipeppr.com/jpadie)

## OpenCNCPilot
<img src="https://github.com/bdring/FluidNC/wiki/images/senders/opencncpilot.png" width="600">

* [Github](https://github.com/martin2250/OpenCNCPilot)

## Grbl Panel

<img src="https://github.com/bdring/FluidNC/wiki/images/senders/Grbl-Panel-Example.jpg" width="600">

[Website](https://github.com/gerritv/Grbl-Panel/wiki)

## Ultimate CNC

<img src="https://github.com/bdring/FluidNC/wiki/images/senders/ultimate_cnc.png" width="600">

[Website](https://ultimatecnc.softgon.net/en/home)