## FluidNC Controller Design Best Practices



### ESP32

The ESP32 must be the dual core 240MHz version (ESP32-S2). Any memory size above 4Meg will work. Currently the pre-compiled version will only use 4Meg. The rest of the memory will not be accessible unless you compile yourself with a custom partition. Ask on discord about this.

##### S3

We do not support that new chip yet. The libraries we use do not support it. We want to support it as soon as possible. 

##### Module vs. Devkit.

The DevKit mounted in a socket is recommended for first time controller designers. It is cheap and easy to replace. The module is complicated and very layout sensitive.

##### Module layout guidelines

Typically the antenna should hang over the edge of the board. If it must be on the PCB be sure there is no copper under the antenna section by as wide a margin as possible.

The USB connections (D- and D+) to the USB/Serial chip should be as short as possible and equal lengths. 

##### 5V

Be careful that the USB 5V is not overloaded. Consider a diode that allows the main 5V to power the ESP32, but the USB cannot power the rest of the controller.

The ESP32 can pull spikes of current when turning on the radios. Be sure to add some capacitance on the 5V near the ESP32.

### IS2O Chips

The firmware is designed for 74AHCT595 chips. The "T" is important if you want TTL compatibility.

### Inputs

##### Voltage

The ESP32 is a 3.3V part. Do not input 5V to the chip or it will eventually break.

##### Pulling Resistors

Pins 36 through 39 do not have internal pull up or pulldown capability. You should add that to your controller. The internal pulling resistors are quite high. You may want to add 5k-10k of additional external pullups. 

##### Electrical debouncing, noise and spikes

It is best to add features to eliminate false triggers due to noise. Low pass filters, Schmitt triggers will help. Opto isolation will protect the ESP32 from spikes.

### Outputs



### Connection Labeling

Rather than labeling things like output 1 or mist, consider using the actual IO pin number.

Consider labeling axes as motor numbers. You don't know if someone will use them XYZA or XYYZ

  



   