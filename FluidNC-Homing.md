# FluidNC limit switch and homing setup

### Overview

The setup of the limit switches in FluidNC is very flexible. This allows it  to be both feature rich and allows for very low input pin count. It supports basic axes as well as ganged axes with squaring. Some key are under the **homing:** group for the axis and some are under the **motor<0 or 1>**: group.

An IO pin can only be used once. You can use parallel or series wiring for multiple switches, but you can never assign the input to more than one item in your config file.

**Note:** For a deeper explanation of machine space setup, [see this page](https://github.com/bdring/FluidNC/wiki/Machine-Space-and-Homing).

### Homing group keys

These key are for the axis. Even if an axis more than one motor, it still homes towards one end and at a specific speed.

 - **cycle:** This puts the axis on a homing cycle. Homing cycles allow you to home one axis at a time or group a few axes into a single cycle. Active cycles start at 1. Anything lower than 1 will be an inactive cycle and no homing will occur with $H. Typically you would put the Z axis one cycle 1 and the other axes or higher cycles.
 - **positive_direction:** This controls the direction the axis homes. If this true it will home in the positive direction. Positive means moving towards a higher position value.
 - **mpos_mm** This sets the machine position of the homing switch. If you want the machine position to be zero at the switch set this to zero. Keep in mind the homing direction and the pulloff_mm values when you choose this number. It might be a little confusing, but it is a very powerful feature.
 - **seek_mm_per_min:** This is usually a faster rate to do the initial seeking of the switch
 - **feed_mm_per_min** The speed the axis will move to the switch to set the location
 - **settle_ms:** The sets the amount of time the machine will pause between moves to allow the machine to settle. A few milliseconds is typically good. 
 - **seek_scaler:** This sets how far the machine will move to try to find the switch. It is multiplied by the **max_travel_mm:** of the axis. You typically want a number slightly higher than 1.
 - **feed_scaler:** This sets how far the machine will move to try to find the switch in the feed phase of homing. It is multiplied by the **pulloff_mm:** of the axis. You typically want a number slightly higher than 1.


```yaml
homing:
      cycle: 2
      positive_direction: false
      mpos_mm: 150.000
      feed_mm_per_min: 100.000
      seek_mm_per_min: 200.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100
```



### motor keys for homing 

The affects the specific motor doing the homing. It allows you to define different values for a 2 motor axes.

- **limit_neg_pin** This is the pin used for the limit switch in the negative direction of travel 
- **limit_pos_pin** This is the pin used for the limit switch in the positive direction of travel 
- **limit_all_pin** Use this if you are using one switch input for more than one switch. The drawback to using switches at both ends on one input, is if a switch is activated before homing. It does not know which one, so it cannot pull off. You must do it manually.
- **hard_limits** This is used to apply hard limits to to all the switches on this motor. Hard limits force an alarm mode, with all motion stopped when a limit switch is touched. It is a rapid uncontrolled stop that will lose position. You should rehome the machine after a hard limit alarm.
- **pulloff_mm:** This sets how far the motor will back off of the switch after touching. If you have a 2 motor axis and your switches are not accurately alighned, you can give each axis a slightly different value.

```yaml
motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: gpio.33:pu
      hard_limits: true
      pulloff_mm:1.000
```

### Soft and Hard Limits

These control whether you can move the axis past its endpoints. You can or none, either or both of these features.

Hard limits use switches to stop the motion when you get to an end. It only works if you have switches at the both ends. If it hits a switch motion is immediately stopped, an alarm is given and accurate position is lost. You must rehome. Since they are controlled by switches this is defined at the same level as the switches.

Soft limits are determined by the controller. If you send a command that would send it beyond the limits it blocks that command. It does a safe stop and position is not lost. It requires that you home the machine before using them, so the machine accurately knows where it is.



### Restrictions

If you specify a **limit_all_pin**, you cannot specify a **limit_neg_pin** or a **limit_pos_pin**. 

### Testing

You can view the real time switch status in a test mode by sending the **$limits** command. The status of the switches will be displayed on the serial console. Activate switches and you should see it in the reporting.  It uses lower case for motor0 and upper case for motor1. If you have an _all switch, the same switch should report for a positive and negative end. Send **"!"** to exit this mode and return to normal control mode. It can take a few seconds to react to the **!** character and stop. 

It will look like this

```
$limits
Homing Axes: xyz
Limit  Axes: xyz
  PosLimitPins NegLimitPins
: x            x
: x     X        
```
Here is one with explanations added.
```
$limits                       (The command to start the reporting)
Homing Axes: xyz              (Your config file has a homing section for motors x,y, & z)
Limit  Axes: xyz              (Axes x,y, & z have limit switch pins defined in the config file)
  PosLimitPins NegLimitPins   (A header for the reporting below it)
: x            x              (motor0 has a positive x and negative x switch active. Could be an all switch)
: x     X                     (motor0 and motor1 have positive switches active)
:                             (No switches active)
!                             (The command to stop the recording)
```

### Axis Squaring
  
Axis squaring uses 2 homing switches to make sure the axis is squared during homing. It requires 2 motors and a separate switch input for each side. If it sees this in the config file, squaring will be used. This allows us to use a stress free method. This means no side will move without the other if it does not have to. If your axis starts out square, it will never be pulled out of square (stressed) during the squaring.

The above method assumes your switches are mounted squarely. That is definitely the ideal setup. If this is not the case, you can use **pulloff_mm** settings in the config file to compensate for this. This is the amount the motor reverses after touching the switch. By using different values for each motor, you can compensate for misaligned switches.  

### Examples

#### Single motor axes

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

#### Ganged Motor axes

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

### Ganged motors with one switch input.

This configuration is not allowed in FluidNC. We use a stress free squaring method that requires separate switch inputs for each axis. With stress free squaring, if the axis starts out square, homing will never move it out of square.

### Switch Noise, Debouncing and False Triggers.

There is no firmware debouncing at this time. Controllers should have have circuits to mitigate noise on all inputs. A simple R/C filter usually does it, but adding schmitt triggers or optos can help as well.

If you use switches that close to ground in a normally closed arrangement that can be more robust to noise. The connection to ground will have a much lower impedance than a pull up and the noise will have a harder time affecting the signal. A normally closed closed limit switch is also fail safe. A break in the circuit will immediately be noticed with hard limits or before a homing attempt.   

## Trouble Shooting

If you get strange behavior, you might need pull up or pull down resistors. External ones in the 3k-10k range work well. You can also apply ESP32 ones to many pins in firmware with the **:pu** or **:pd** [pin attribute](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes). It is a good practice to put these in your config file even if you have external ones, so people reading your file will know. 


