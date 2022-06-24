# FluidNC Limit Switch and Homing Setup

### Overview

The setup of the limit switches in FluidNC is very flexible. This allows it  to be both feature rich and allows for very low input pin count. It supports basic axes as well as ganged axes with or without squaring. Some keys are under the **[homing:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#homing)** group for the axis and some are under the **[motor<0 or 1>:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#motors)** group.

An IO pin can only be used once. You can use parallel or series wiring for multiple switches, but you can never assign the input to more than one item in your config file.

### Soft and Hard Limits

These features control whether you can move the axis past its endpoints. You can use neither, either or both of these features.

Hard limits use switches to stop the motion when you activate a limit switch. Ideally you have switches at both ends. If it hits a switch motion is immediately stopped, an alarm is given and accurate position is assumed to be lost. You must rehome. Since this feature is controlled by switches this is defined at the same level as the switches. Hard limits alarms will not occur during homing.

Soft limits are determined by the range of motion. If you send a command that would send it beyond the range it blocks that command. It does a safe stop and position is not lost. You should home the machine, so the machine accurately knows where it is. The soft limit range of each axis is shown in the startup messages. These values are in machine coordinates, not work coordinates. Most gcode uses work coordinates. If you are getting unexpected soft limit errors, check your work offsets.


```
[MSG:INFO: Axis X (0.000,300.000)]
```

### Testing

You can view the real time switch status in a test mode by sending the `$limits` command. The status of the switches will be displayed on the serial console. Activate switches and you should see it in the reporting.  It uses lower case for motor0 and upper case for motor1. If you activate a **[limit_all_pin:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#limit_all_pin)** switch, it will report report for a positive and negative end. Send `!` to exit this mode and return to normal control mode.

It will look like this:

```
$limits
Homing Axes: xyz
Limit  Axes: xyz
  PosLimitPins NegLimitPins
: x            x
: x     X
```
Here is one with explanations added:
```
$limits                       (The command to start the reporting)
Homing Axes: xyz              (Your config file has a homing section for motors x,y, & z)
Limit  Axes: xyz              (Axes x,y, & z have limit switch pins defined in the config file)
  PosLimitPins NegLimitPins   (A header for the reporting below it)
: x            x              (motor0 has a positive x and negative x switch active. Could be an all switch)
: x     X                     (motor0 and motor1 [upper case] have positive switches active)
:                             (No switches active)
!                             (The command to stop the recording)
```

### Axis Squaring

Axis squaring uses 2 homing switches to make sure the axis is squared during homing. It requires 2 motors and a separate switch input for each side. If it sees this in the config file, squaring will be used. This enables a stress free method. This means no side will move without the other if it does not have to. If your axis starts out square, it will never be pulled out of square (stressed) during the squaring.

The above method assumes your switches are mounted squarely. That is definitely the ideal setup. If this is not the case, you can use **[pulloff_mm:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#pulloff_mm]** settings in the config file to compensate for this. This is the amount the motor reverses after touching the switch. By using different values for each motor, you can compensate for misaligned switches.

### Examples

#### Single Motor Axes

- One switch on the homed direction side

```yaml
x:
  motor0:
    limit_neg_pin: gpio:2
```

- Separate inputs for the positive and negative ends
```yaml
x:
  motor0:
    limit_neg_pin: gpio:2
    limit_pos_pin: gpio:2
```

#### Ganged Motor Axes

 - 2 independent switches on the homed end of each side
```yaml
x:
  motor0:
      limit_neg: gpio:2
  motor1:
      limit_neg: gpio:3
```
 - 4 independent switches
```yaml
x:
  motor0:
      limit_neg_pin: gpio:2
      limit_pos_pin: gpio:3
  motor1:
      limit_neg_pin: gpio:4
      limit_pos_pin: gpio:5
```

 - One side with an all switch and the other with pos, neg or both

```yaml
x:
  motor0:
      limit_all_pin: gpio:2
  motor1:
      limit_neg_pin: gpio:4
      limit_pos_pin: gpio:5
```

### Ganged Motors with One Switch Input

This configuration is not allowed in FluidNC. We use a stress free squaring method that requires separate switch inputs for each axis. With stress free squaring, if the axis starts out square, homing will never move it out of square.

### Normally Open (N.O.) vs. Normally Closed (N.C.)

You can use N.O. or N.C. switches. Both will require a pulling resistor for the open state. The closed state has lower impedance because the open state uses a resistor to set the voltage and the closed state is a direct connection. This means N.C. is less likely to falsely trigger due to noise during normal operation.

## Trouble Shooting

 - <a name="floating_pins"> **floating pins** If you get strange behavior, you might need pull up or pull down resistors. External ones in the 3k-10k range work well. You can also apply ESP32 ones to many pins in firmware with the **:pu** or **:pd** [pin attribute](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes). It is a good practice to put these in your config file even if you have external ones, so people reading your file will know.

 - <a name="inverted_reporting"> **Inverted Reporting** If the switches are [reporting](https://github.com/bdring/FluidNC/wiki/FluidNC-Homing#testing)  backwards from what you want, you need to change the active state attribute of the switch (**:low** vs **:high**). If you don't have an active state attribute, it assumes **:high**

   - like  **limit_neg_pin: gpio.32:low** vs. **limit_neg_pin: gpio.32:high**  


