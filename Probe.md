<img src="https://github.com/bdring/FluidNC/wiki/images/3axis_probe.jpg" width="300">

[image credit](https://makerparts.ca/products/makerparts-xyz-touch-plate?variant=16094253580382)

### Config File

**check_mode_start:** This will force a probe check before a probe is started.

```yaml
probe:
  pin: gpio.12
  check_mode_start: true
```

### Setup

Make sure the pin has the right [attribute for active high or low](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes). You can verify this by sending the ['?' status command](https://github.com/bdring/FluidNC/wiki/Serial-Protocol#pin-section).

### Use the probe

Basic probing uses a G38.2 command to probe to a switch or electrical contact. You can adjust the [active state](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes) of the signal with the high/low attribute.

If you set **check_mode_start: true** it will verify the probe is not touched before the move. If it is you will get an alarm 4

If the probe move completes without activating a probe input it will fail with an alarm 5.

If the probe is successful it will issue a message like this `[PRB:151.000,149.000,-137.505:1]` with the machine position at the time of the touch specified. The `1` at the end specifies a successful probe. At touching the machine will decelerate to a stop. This means the machine location will differ from the location in the message after the probe. It is usually only a tiny amount, but you should account for it.

If the probe fails, it will issue a message like this `[PRB:0.000,0.000,0.000:0]`. The 0 at the end indicates a failed probe.

You need to specify move axis parameters and a feedrate.
- **[G38.2 Z-5 F200](https://linuxcnc.org/docs/2.6/html/gcode/gcode.html#sec:G38-probe)** This would probe towards the work position Z-5 with a feedrate of 200.
- **[G38.2 G91 Z-5 F200](https://linuxcnc.org/docs/2.6/html/gcode/gcode.html#sec:G38-probe)** The G91 parameter will cause it to move down in Z by 5 with a feedrate of 200. Note: Be aware that G91 will persist and affect subsequent gcodes. You should reset it to G90 if that was the previous mode.

You can probe towards any point in any or multiple axes at once.

### Setting Work Zero

The value in the PRB message is the exact point where the probe activates. The machine will then decelerate to a stop. The machine will no longer be at the probe point even if the probe is going slowly. The best way to set a work zero is to use the [**G10 L2 Px**](https://linuxcnc.org/docs/2.6/html/gcode/gcode.html#sec:G10-L2_) command with x being the coordinate system. P0 would be the current system. P1 through P6 would be used to specify [G54-G59](https://linuxcnc.org/docs/2.6/html/gcode/gcode.html#sec:G54-G59_3). To set the current work Z to 0 after getting **[PRB:151.000,149.000,-137.505:1]** send **G10 L2 P0 Z-137.505**, using the z value from the PRB message. If you have a plate or other offset, just add that to the PRB value.

### Optional "P" parameter

You can use an optional "P" parameter that specifies the thickness (or offset from 0) of the probe device, like a plate or puck.

Upon successful probe the offset of the current system is zeroed with the P value applied. This will makes it much easier for displays and senders to deal with probing.

Example: G38.2 G91 F80 Z-20 P8.00

This will probe an incremental (G91) amount of -20 in Z. It will set the probe location to 8.00 on the Z axis in the current work coordinate system. 

**Notes:** 
 - After the probe touch, the status will show the axis location to be a little off from the probe location.  This is due to the deceleration after the probe touch. The probe location is accurate to the actual touch point. If you want to minimize the the over travel use a lower speed (best) or faster acceleration (in your config file). 
 - You can only specify movement in one axis when you use the P parameter.
