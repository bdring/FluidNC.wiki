# FluidNC Limit Switch and Homing Setup

### Overview

The setup of the limit switches in FluidNC is very flexible. This allows it  to be both feature rich and allows for very low input pin count. It supports basic axes as well as ganged axes with or without squaring. Some key are under the **[homing:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#homing)** group for the axis and some are under the **[motor<0 or 1>:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#motors)** group.

An IO pin can only be used once. You can use parallel or series wiring for multiple switches, but you can never assign the input to more than one item in your config file.

### Homing Group Keys

These key are for the axis. Even if an axis more than one motor, it still homes towards one end and at a specific speed.

- **[cycle:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#cycle)**
- **[allow_single_axis:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#allow_single_axis)**
- **[positive_direction:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#positive_direction)**
- **[mpos_mm:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#mpos_mm)**
- **[seek_mm_per_min:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#seek_mm_per_min)**
- **[seek_scaler:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#seek_scaler)**
- **[feed_mm_per_min:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#feed_mm_per_min)**
- **[feed_scaler:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#feed_scaler)**
- **[settle_ms:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#settle_ms)**

```yaml
homing:
      cycle: 2
      allow_single_axis: true
      positive_direction: false
      mpos_mm: 150.000
      feed_mm_per_min: 100.000
      seek_mm_per_min: 200.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100
```

### Motor Keys for Homing

These affect the specific motor doing the homing. It allows you to define different values for a 2 motor axes.

<!-- 
  linked these to the locations found in 'Config-Item-Reference' 
  NOTE: the descriptions here are not consistent with the links. Which is the SSOT?
-->
- [**limit_neg_pin:**](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#limit_neg_pin) This is the pin used for the limit switch in the negative direction of travel 
- [**limit_pos_pin:**](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#limit_pos_pin) This is the pin used for the limit switch in the positive direction of travel 
- [**limit_all_pin:**](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#limit_all_pin) Use this if you are using one switch input for more than one switch. The drawback to using switches at both ends on one input, is if a switch is activated before homing. It does not know which one, so it cannot pull off. You must do it manually.
- [**hard_limits:**](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#hard_limits) This is used to apply hard limits to to all the switches on this motor. Hard limits force an alarm mode, with all motion stopped when a limit switch is touched. It is a rapid uncontrolled stop that will lose position. You should rehome the machine after a hard limit alarm.
- [**pulloff_mm:**](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#pulloff_mm) This sets how far the motor will back off of the switch after touching. If you have a 2 motor axis and your switches are not accurately aligned, you can give each axis a slightly different value.

```yaml
motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: gpio.33:pu
      hard_limits: true
      pulloff_mm:1.000
```

### Soft and Hard Limits

These features control whether you can move the axis past its endpoints. You can use neither, either or both of these features.

Hard limits use switches to stop the motion when you activate a limit switch. Ideally you have switches at the both ends. If it hits a switch motion is immediately stopped, an alarm is given and accurate position is assumed to be lost. You must rehome. Since this feature is controlled by switches this is defined at the same level as the switches. Hard limits alarms will not occur during homing.

Soft limits are determined by the range of motion. If you send a command that would send it beyond the range it blocks that command. It does a safe stop and position is not lost. You should home the machine, so the machine accurately knows where it is. The soft limit range of each axis is shown in the startup messages. These values are in machine coordinates, not work coordinates. Most gcode uses work coordinates. If you are getting unexpected soft limit errors, check your work offsets.


```
[MSG:INFO: Axis X (0.000,300.000)]
```

### Testing

You can view the real time switch status in a test mode by sending the `$limits` command. The status of the switches will be displayed on the serial console. Activate switches and you should see it in the reporting.  It uses lower case for motor0 and upper case for motor1. If you activate a **[limit_all_pin:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#limit_all_pin]** switch, it will report report for a positive and negative end. Send `!` to exit this mode and return to normal control mode.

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

## Trouble Shooting

If you get strange behavior, you might need pull up or pull down resistors. External ones in the 3k-10k range work well. You can also apply ESP32 ones to many pins in firmware with the **:pu** or **:pd** [pin attribute](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes). It is a good practice to put these in your config file even if you have external ones, so people reading your file will know.

