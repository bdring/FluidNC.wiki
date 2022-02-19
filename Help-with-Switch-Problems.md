## Help with Switch Problems

### Checking Switch Status.

The active/inactive status of all switches can be checked with the "?" command. The status will look something like this...

```Boo
<Run|MPos:351.154,0.000,-135.983,10.477|FS:1200,0|Pn:X>
```

Active means the switch is in the position that reports the event. Normally closed and normally will each have an active state.

The **Pn:X** part will only show if at least one switch is active. In this case, the X limit switch is currently being read in the active state. Every switch can be checked. These are the possible switches you could see **PXYZABCDRHS**

- P = Probe
- XYZABC = The axis limit switches. The axis letter will show if any of the switches used for that switch are active.
- D = Door
- R = Reset
- H = Hold
- S = Start

Check all your switches in in the active and inactive states and make sure the status query response show the correct status in both states. 

There is also the **$Limits/Show** or **$Limits** command. This will send the limit switch status every 500ms. Send **!** to stop it. 

```
Send ! to exit
Homing Axes: xyz
Limit  Axes: xyz
  PosLimitPins NegLimitPins
: X
:  
:  Y
:  Y
:  
:   Z
```



### Inverted States

If your switches are reporting inverted from what you expect you can change the active state using the [active state (high/low) attribute](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes) for each switch.

### Switch Pull Ups

Note: a few I/O pins (34 through 39) require external pull ups (or down) resistors. If you do not have resistors on these pins, the I/O pin will "float" and not have a deterministic" state when the switch contacts are open. Most ESP32 CNC controller PCBs, that use these pins have a pull up installed already.

### Startup Issues

Many switches are checked by default on startup and others are optionally checked on startup. The control and macro switches are always checked. The machine cannot run with these active. There is no reason for them to be on continuously and must be not be active before using the machine. Other switches such as the probe and limits are optionally checked. See these settings.

- **check_limits:** (under **start** section)
- **check_mode_start** (under **probe** section)

### Homing

Homing is controlled by a lot of settings. Don't expect a home all (**$H**) to work as soon as you hook up the motors. If you reduce the homing and switch features, you are more likely to have success and understand any problems. You can add features after basic homing works. Use a [standard serial port](https://github.com/bdring/Grbl_Esp32/wiki/Serial-Port-Setup-and-Usage) rather than a gcode sender if you can.

Here is how the basic homing cycle works. It first looks at the state of the switch. If the switch is not active it starts moving towards (seek) the switch. If the switch is active, it assumes it is touching the switch and it will attempt to pull off the switch (opposite of the intended homing direction). If it still has not de-activated the switch after the full **pulloff_mm** distance, it issues an  alarm 8: (Homing Fail Pulloff). If the switch was not active at the beginning the machine will move towards the switch until it touches. It will move a maximum off **max_travel_mm** to seek the switch. It then backs off to clear the switch and does a second approach and pull off at a slower speed.

### Here is a good plan to setup homing.

Config settings. Most of these must be set for each axis. If you don't see them in your config file, the system will be using defaults. Check the wiki

- **hard_limits: false** (This will prevent alarms while testing)
- **soft_limits: false** (soft limits only work after homing is set up)
- **allow_single_axis: true** (allows you to test one axis at a time)
- **pulloff_mm: 5.00** (this is a large value that will clear most switches)
- **feed_mm_per_min: 100.000** (A safe speed)
- **seek_mm_per_min: 200.000**  (A safe speed)
- **positive_direction: true or false**  (Set to true if you want it to home in the positive direction of travel)
- Make sure switches are defined for each axis at least at ends indicated in the item above.

### Testing

Here is a  test plan. Read **all** the items before you try anything.  Do each step in order and correct problems before moving on. Ideally you do all of these commands from a keyboard using the fluidterm serial terminal. It makes sure you are sending exact commands rather than clicking on buttons and you can send Ctrl+X to immediately stop all motion. Be ready to stop the machine because it will likely crash a few times.

- Restart the controller with CRTL+R in Fluidterm or click the reset button on the ESP32.

- Make sure you have no errors or warnings in the startup text. Send $Startup/Show at any time to see the saved startup text. If there are problems fix them before moving on.

- Send  **?** to get the status. If you are not in **Idle** mode, send **$X** to get into that mode.

- Send the **$Limits** command to see the limit switch status. It should not show any switches active. Now activate each switch. You should see the switches indicated when the switches are activated. Fix any problems before moving on. Each switch should be correct in the active and not active state. Ideally you would manually move the machine to the switch to make sure the machine can activiate the switch. You can disable motors with the **$MD** They will automatically reactivate.

- Test the motion on each axis. Send short jogging commands like this **$J=G91 X10 F100** this would move axis X 10mm in the positive direction. **$J=G91 X-10 F100** would move X negative direction. It is very important that the motion moves exactly the amount specified and in the correct direction.

- Start with the X axis. Manually move it to the middle of travel before you try homing. Be ready to stop the motion with **CTRL-X** or by resetting the controller. 

- Send **$HX**. The machine should slowly move in the direction of travel towards the switch.

  - If it moves only 5mm and stops with an alarm, you most likely had the switch active before you started to home. It was trying to pulloff the switch
  - If it moves the wrong direction, more than 5mm it means your homing direction is wrong. Change the value of the **positive_direction:** config item for the axis.
  - If it is moving towards the switch, let it continue. If you can safely touch the switch by hand, try it by quickly touching and releasing the switch. The motion should stop and pull off. If that worked, try it again and allow the machine to activate the switch.

  