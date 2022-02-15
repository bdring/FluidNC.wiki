# Jogging FluidNC

FluidNC uses the Grbl v1.1 jogging method. See the [Grbl wiki](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Jogging) for more details.

### FluidNC Differences

The one change we have made concerns soft limits. With Grbl, if you have soft limits enabled and attempt to jog outside the range, you will get a soft limit alarm. With FluidNC, the jog will be constrained to the soft limit range. For example: If 300 is the maximum end of travel and you attempt to jog to 350. The machine will jog to 300 and stop.

 This was done to allow a simpler method of continuous jogging. Continuous jogging is typically used with a button on a gcode sender. The button down event starts a jog and the button up event stops it. You would send a command like **$J G91 X1000 F1000** where the X distance is longer than you intend to jog. FluidNC will adjust the value to prevent hitting the limits, so it will work regardless of the location. If the value you use for the distance is less than range, the jog will stop after moving the full distance. You could then click the button again. As soon as you release the button the machine will decelerate to a stop.