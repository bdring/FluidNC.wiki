# Probe



<img src="https://github.com/bdring/FluidNC/wiki/images/3axis_probe.jpg" width="200">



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

If the probe is successful it will issue a message like this `[PRB:151.000,149.000,137.505:1]` with the machine position at the time of the touch specified. The `1` at the end specifies a successful probe. At touching the machine will decelerate to a stop. This means the machine location will differ from the location in the message after the probe. It is usually only a tiny amount, but you should account for it.

If the probe fails, it will issue a message like this `[PRB:0.000,0.000,0.000:0]`. The 0 at the end indicates a failed probe.

You need to specify move axis parameters and a feedrate.
- **G38.2 Z-5 F200** This would probe towards the work position Z-5 with a feedrate of 200.
- **G38.2 G91 Z-5 F200** The G91 parameter will cause it to move down in Z by 5 with a feedrate of 200

You can probe towards any point in any or multiple axes at once.

