# FluidNC Motor Setup

 - [stepping:](#stepping)
 - [axes:](#axes)
   - [x:|y:|z:|a:|b:|c:|](#axis-letter)
     - [homing:](#homing)
     - [motor0:|motor1:](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#motors)
     - [[standard_stepper:](#standard_stepper)|[stepstick:](#stepstick)| [tmc_2130:](#tmc_2130) |[tmc_5160:](#tmc_5160) | ... ] 

---
## stepping:

This is an important section for the motors. 

- <a name="engine">**engine:** 
  - Type: [Enumeration](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#Enumeration) (**RMT**| **TIMED**| **I2S_STATIC** | **I2S_STREAM**)
  - Default: RMT
  - Details: This is the determines the method the steps are generated in firmware. All of your step pins must be compatible with the stepping/engine type you use. The supported types are . 
    - **RMT** This only works with native ESP32 gpio pins.
    - I2SO Types. These must be used with external I2SO hardware. If you use I2SO hardware you must have a valid I2SO definition in your config file.
      - **I2S_STATIC** This type is more tightly integrated with the timing of the motion engine
      - **I2S_STREAM** is faster. **I2S_STREAM** automatically switches to **I2S_STATIC** when needed to react precisely to external inputs for things like probing and homing. **I2S_STREAM** is generally best for most users.  
    - **TIMED** is not efficient and generally should not be used.  

- <a name="idle_ms">**idle_ms:** 
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 0-255
  - Default: 250
  - Details: After all motion has stopped the motors will be disabled after this many milliseconds.  If this value is 0-254, the disable pin signals will activated that many milliseconds after the the last step is completed. 255 means the motors will stay enabled. Most people would typically use 255. Note: You can manually disable the motors at any time with the $MD command ✪ (Ref).

- <a name="pulse_us">**pulse_us:** 
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 0-10
  - Default: 4
  - Details: This is the duration of the step pulse. Keep in mind that making a long pulse duration will limit the max speed ✪ (Ref).

- <a name="dir_delay_mus">**dir_delay_us:** 
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 0 -10
  - Default: 0
  - Details: This is the delay needed between a direction change and a step pulse. Many drivers do not need a delay here.

- <a name="disable_delay_ms">**disable_delay_us:** 
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 0-10
  - Default: 0
  - Details: Some motors need a delay from when they are enabled to when they can take the first step.

- <a name="segments">**segments:** 
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 6-20
  - Default: 12
  - Details: This sets the number of segment buffers. You should leave this at the default, unless you are trying to fine tune a special application.


Example

```yaml
stepping:
  engine: I2S_static
  idle_ms: 250
  pulse_us: 2
  dir_delay_us: 1
  disable_delay_us: 0
  segments: 6
```

## Speed Limitations

Step signals are sent as pulses. Each pulse has a duration as described above. The **pulse_us** is the "on" duration of the pulse. It typically needs an equal "off" duration. Other parameters like **dir_delay_us** also can contribute to the total duration of each pulse. The absolute maximum number of pulses you can send per second (Hz) is 1/(total pulse time). This has nothing to due with the speed of the processor, it is just math. Realistically the fastest you can go is in the 100kHz-125kHz range. This will be slower if you are using long pulse durations.

The config items that set this rate are **steps_per_mm** and maximum pulse rate. Here is the equation to find this rate. 
```
(steps_per_mm * (maximum pulse rate) / 60)
```

Therefore, you can see that **steps_per_mm ** has a big impact. Do not use a larger number than you need, or max speed will suffer. Consider lowering your microstepping to get a lower **steps_per_mm**.

Some of this math is checked when the config file is loaded. You may get errors if rates are exceeded, you may also get crashes. 

The speed of the processor can also come into play if a lot of processor time is required per step. High density laser engraving is one example.

## Axes

- <a name="shared_stepper_disable_pin">**shared_stepper_disable_pin**

  - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin)
  - Range: gpio or I2SO 
  - Default: NO_PIN
  - Details: This is a pin that is wired to multiple motor drivers (typically all). This toggles with the motor enable/disable feature. You can also assign pins at the individual motor level ✪ (Ref). 

- <a name="shared_stepper_reset_pin">**shared_stepper_reset_pin:** 

  - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin)
  - Range: gpio or I2SO
  - Default: NO_PIN
  - Details: This is a pin that is wired to multiple motor drivers. This is a feature commonly found on stepstick driver sockets. Currently this only sets the voltage at turn on and it stays that way. You can also assign pins at the individual motor level.

  Example

```yaml
axes:
  shared_stepper_disable_pin: NO_PIN
  shared_stepper_reset_pin: NO_PIN
```

## Axis letter

```yaml
axes:
  [x:|y:|z:|a:|b:|c:]
```

#### Axis letters & Linear vs. rotary axes.

You must use the axes in order. If you want an XZ machine you will have to have a Y. If you do not define a Y, FluidNC will define a virtual one without any outputs. This requirement is due to a reporting issue. The reporting sends values like 000.000, 000.000, 000.000. The axes are not labeled, so you assume they are in XYZABC order.

XYZ are traditionally linear axes and ABC are considered rotary axes. Some systems extend the linear axes with UVW. We don't have that yet. You can pretend ABC are linear. The catch is if you should not have FluidNC report in inches. It uses millimeters internally and scales to inches them for reporting. It would not scale ABC, because it assumes they are a universal scale like degrees or radians that do not change for inches.

TLDR: OK to use as ABC as linear. It is best if you work in millimeters. Do not report in inches.

  - <a name="steps_per_mm">**steps_per_mm:** 
    - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
    - Range: 0.001 to 100000.000
    - Default: 80.000
    - Details: This is a float value for the resolution of the axis. These are steps from the perspective of the controller. If you have a microstepping driver, you should multiply the motor steps by that value. 
  - <a name="max_rate_mm_per_min">**max_rate_mm_per_min:**
    - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
    - Range: 0.001 to 100000.000
    - Default: 1000.000
    - Details:
  - <a name="acceleration_mm_per_sec2">**acceleration_mm_per_sec2:**
    - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
    - Range: 0.001 to 100000.000
    - Default: 25.000
    - Details:
  - <a name="max_travel_mm">**max_travel_mm:** 
    - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
    - Range: 0.1000 to 10000000.0
    - Default: 1000.000
    - Details: This value is the working range of the axis. It is measured from the position after the axis done pulling off the switch to the other end of travel. If you have a limit switch at the other end of travel and use hard limits, you should set the travel a little less, so the soft limit will take effect before the switch is touched.
  - <a name="soft_limits">**soft_limits:** 
    - Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#boolean)
    - Default: false
    - Details: Soft limits prevent commands that would cause the machine to exceed the travel. Jog commands will be constrained in this mode, so it is not possible to get a soft limit alarm while jogging. The jog will stop before the ends of travel.


Example


```yaml
axes:
  x:
    steps_per_mm: 800.000
    max_rate_mm_per_min: 4500.000    
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 180.000
    soft_limits: true
```

### Homing

These keys are for the homing at the axis letter level. Even if an axis has more than one motor, it still homes towards one end and at a specific speed.

- <a id="cycle">**cycle:**  

  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)  
  - Range: -1 to 6  
  - Default: -1
  - Interactions: multi-axis homing cannot be used with CoreXY, because 2 motors are used for each axis move.  
  - Details: A setting of 1 or greater enables the axis for homing with `$H`. Anything lower than 1 will be an inactive cycle and no homing will occur for that axis.  
    	Homing cycles allow you to home axes sequentially or group a few axes into a single cycle for multi-axis homing. Assign the same number to multiple axes to home them in the same cycle.  
    	Typically you would put the Z axis on `cycle: 1` and the other axes on higher cycles.

- <a id="allow_single_axis">**allow_single_axis:**  

  - Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-boolean)  
  - Default: `true`  
  - Details: Allows single axis homing for the axis (example: `$HX` to home the X axis).  
    	Set to false if you do not have limits switches, or to block the command. You might want to block it because a single axis home unlocks the machine even though other axes may not be homed. Soft limits are only accurate on homed axes and will not protect a machine that has not homed all axes.

- <a id="positive_direction">**positive_direction:**  

  - Type: Boolean  
  - Default: true
  - Details: Controls the direction in which the axis moves when homing. true will home in the positive direction, where positive means moving towards a higher position value.

- <a id="mpos_mm">**mpos_mm:**  

  - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-float)  
  - Range: -1000000.000 to 1000000.000
  - Default: 0.000
  - Details: Sets the machine position after homing and limit switch pulloff in millimeters. If you want the machine position to be zero at the limit switch, set this to zero. Keep in mind the homing direction you choose this number.

- <a id="seek_mm_per_min">**seek_mm_per_min**  

  - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)  
  - Range: 1.000 to 100000.000
  - Default: 200.000
  - Details: Usually a faster rate to do the initial seeking of the limit switch.

- <a id="feed_mm_per_min">**feed_mm_per_min**  

  - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
  - Range: 1.000 to 100000.000
  - Default: 50.000
  - Details: Usually a slower rate when in close proximity to the limit switch, to do the pulloff and second touch.

- <a name="settle_ms">**settle_ms**

  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 0 to 1000
  - Default: 250
  - Details: Sets the amount of time (in milliseconds) the machine will pause between moves to allow the machine to settle.

- <a name="seek_scaler">**seek_scaler:**

  - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
  - Range: 1.0 to 100.0
  - Default: 1.1
  - Details: Typically the seek distance will be the **max_travel** for the axis to find the switch before it fails. This is a multiplier to add a little extra to make sure it reaches the switch

- <a name="feed_scaler">**feed_scaler:**

  - Type [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
  - Range: 1.0 to 100.0
  - Default: 1.1
  - Details: Details: This sets the max distance it will travel back to the switch after the first pull off before it fails. This value is multiplied by the pulloff_mm distance. You typically want to travel a little more than the pulloff_mm distance to be sure the switch activates. If you are using switches with a lot of variability or sensorless homing you might a larger value here. 


  Example

  ```yaml
  axes:
    x:
      homing:
        cycle: 2
        allow_single_axis: true
        positive_direction: false
        mpos_mm: 1.000
        seek_mm_per_min: 200
        feed_mm_per_min: 50
        seek_scaler: 1.0
        feed_scaler: 1.0    
  ```

## Motors

Example

```yaml
axes:
  x:
    motor0:
      limit_neg_pin: gpio.33
      limit_pos_pin: NO_PIN
      limit_all_pin: NO_PIN
      hard_limits: true
      pulloff_mm: 1.000
```



 - <a name="limit_neg_pin">**limit_neg_pin:** 
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin)
   - Range: gpio
   - Default: NO_PIN
   - Details: This defines the pin for the limit switch at the negative end of travel. 

 - <a name="limit_pos_pin">**limit_pos_pin:** 
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin)
   - Range: gpio
   - Default: NO_PIN
   - Details: This defines the pin for the limit switch at the positive end of travel. 

 - <a name="limit_all_pin">**limit_all_pin:** 
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin)
   - Range: gpio
   - Default: NO_PIN
   - Details: This pin is used when you want switches at both ends of travel wired to the same pin. If you specify a limit_all_pin:, you should not specify a limit_neg_pin: or a limit_pos_pin:. A drawback to using this type is FluidNC does not know which end of travel is causing the trigger. It cannot determine which way to pulloff to clear the switch. You must clear switches manually before homing.

 - <a name="hard_limits">**hard_limits:** 
   - Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#boolean)
   - Default: false
   - Details: Set this to true when you want to use the switches defined above as hard limits. Hard limits immediately stops all motion when the switch is activated. Position is considered lost and you should rehome. 

 - <a name="pulloff_mm">**pulloff_mm:** 
   - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
   - Range: 0.100 to 100000.000
   - Default: 1.000
   - Details: This is the distance to pull off a touched switch with this motor.


# Motor Types

## standard_stepper

<img src="https://github.com/bdring/FluidNC/wiki/images/external_driver.png" width="300">

- **<a name="step_pin">step_pin:**
  - Type: Pin (output)
  - Range: gpio or i2so
  - Default: NO_PIN
  - Details: Note: external some drivers require an inverted step pulse. You can invert the pulse by changing the [active state attribute](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes) (**:high** or **:low**)
- **<a name="direction_pin">direction_pin:**
  - Type: Pin
  - Range: gpio or i2so
  - Default: NO_PIN
  - Details: This is used to control the direction. You can invert the direction by changing the [active state attribute](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes) (**:high** or **:low**)
- **<a name="disable_pin">disable_pin:**
  - Type: Pin
  - Range: gpio or i2so
  - Default: NO_PIN
  - Details: This is used if your controller uses individual disable pins for each driver. Most basic controllers use a common disable pin for all drivers and that is set elsewhere in the config file. You can invert the direction by changing the [active state attribute](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes) (**:high** or **:low**)

Use this one for external drivers or when only step direction and enable are needed.

example

```yaml
    motor0:
      standard_stepper:
        step_pin: I2SO.5
        direction_pin: I2SO.4
        disable_pin: gpio.16:low
```

See this page for [important information step pulse timing](https://github.com/bdring/FluidNC/wiki/External-Stepper-Motor-Drivers)

## stepstick:

- **[step_pin](#step_pin)**:
- **[direction_pin](#direction_pin)**:
- **[disable_pin](#disable_pin)**:
- <a name="ms1_pin">**ms1_pin**:
  - Type: Pin
  - Range: gpio or i2so
  - Default: NO_PIN
  - Details: This is used to set a voltage to the MS1 pin of the stepstick driver socket. You should specify the active state. This is the state that the pin will be set to. This is typically used to set the microstepping level. Most basic controllers do not route this pin to the controller and use a jumper instead. Example **ms3: i2so.3:high**
- <a name="ms2_pin">**ms2_pin**:
  - Type: Pin
  - Range: gpio or i2so
  - Default: NO_PIN
  - Details: see above
- <a name="ms3_pin">**ms3_pin**:
  - Type: Pin
  - Range: gpio or i2so
  - Default: NO_PIN
  - Details: See above.
- <a name="reset_pin">**reset_pin**: A pin on many stepstick controllers. This pin is only used to set the state of the pin at turn on. It does not do any active features at this time. 

example

```yaml
axes:
  x:
    motor0:
      stepstick:
        step_pin: I2SO.5
        direction_pin: I2SO.4
        disable_pin: gpio.16:low
        ms1_pin: NO_PIN
        ms2_pin: NO_PIN
        ms3_pin: I2SO.6
        reset_pin: NO_PIN
```

#### DRV8825 (Stepstick)

#### A4988 (Stepstick)

#### TB67S249FTG (Stepstick)

<img src="https://github.com/bdring/FluidNC/wiki/images/tb67s249ftg_wiring.png" width=500>

Available at [Pololu](https://www.pololu.com/product/3096). 3.3V-5V Compatible.

AGC is Automatic Gain Control (Like Trinamic Coolstep) This is typically the sleep pin on stepsticks. On the 6 Pack controller this can be controller via the TMC5160 jumper. Use the TMC5160 side to enable it. 



<img src="https://github.com/bdring/FluidNC/wiki/images/tb67s249ftg_jumpers.png" width=500>

DMODE0 through DMODE2 are typically MS1 through MS3 on steps stick. These pins are more commonly connected to jumpers rather than the controller. 

TB67S249FTG example config

```yaml
      stepstick:
        step_pin: I2SO.5
        direction_pin: I2SO.4
        disable_pin: I2SO.7:low
        ms1_pin: NO_PIN
        ms2_pin: NO_PIN
        ms3_pin: I2SO.6:high
        reset_pin: NO_PIN
```



# Trinamic Drivers

Trinamic drivers have many features that can be set by FluidNC. These drivers are typically completely powered by the motor voltage. Vcc pins are only used for I/O voltage reference. Therefore, the motor voltage **must be on at all times** to use these. The ESP32 on the controller can often be powered by the USB connection, but the motors cannot. If the motor voltage is not present at turn and the ESP32 is powered by the USB, the drivers will not respond. If the drivers are failing the startup tests, try clicking the ESP32 reset button when the main power is on.

There is a command that allows you to run the motor driver initialization at any time. It is **$Motors/Init** or **$MI**. If you forget to turn on the main power, you can turn on the power and then send the **$MI** command. A message will be sent regarding the the success or failure of that. You can send that command whenever you want to check the motor status (not in run mode)

Examples

```
[MSG:ERR: X Axis driver test failed. Check connection]
[MSG:ERR: Y Axis driver test failed. Check motor power]
[MSG:ERR: Z Axis driver test passed]
```

We are not experts on these drivers. We use a third party open source library ([TMCStepper](https://github.com/teemuatlut/TMCStepper)) to control them. We do not know the best register settings for them. Many of them will be specific to your machine and motors. You will have to experiment. They are generally great drivers, but temperamental. Please don't expect the FluidNC developers to solve your issues with these motors.

Note: You can buy some Trinamic drivers on modules in "stand alone" or "stepstick" mode. These cannot be setup by FluidNC and you should configure them as [stepstick](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#stepstick) drivers.   

## SPI Controlled (TMC2130 and TMC5160)

SPI controlled drivers use [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface) (Serial Peripheral Interface) to directly control the features and modes of the driver. SPI has 2 modes, independent and daisy chain mode. This depends on how the SPI is wired on the controller.

<img src="https://github.com/bdring/FluidNC/wiki/images/SPI_normal.png" width="300"> daisy chain <img src="https://github.com/bdring/FluidNC/wiki/images/spi_daisy_chain.png" width="300">

For independent mode each driver needs its own **[cs_pin:](#cs_pin)**. They do not use a **[spi_index:](#spi_index)**, so each **[spi_index:](#spi_index)** should be set to -1.

In daisy chain mode they all use the same **[cs_pin:](#cs_pin)**, but each requires it's own **[spi_index:](#spi_index)**. The **[spi_index:](#spi_index)** is a number from 1 to how many drivers you have. The **[spi_index:](#spi_index)** indicates the position of the driver on the SPI daisy chain. You must set the index based on the PCB design and axis letter order.

In a daisy chain arrangement, MOSI loops through all the motors, and then returns to the controller as MISO. To write to the second driver, you write to the first with the data for the second driver, then write dummy data to the first to push the first data to the second. Reading data has the same issue when you have to push the data through the drivers at the end of the chain. There the FluidNC needs to know about all drivers, even ones you are not using. You must define something for all drivers.

## tmc_2130

Links
 - [Trinamic Datasheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2130_datasheet.pdf)
 - [BigTreeTech V3.0 Github](https://github.com/bigtreetech/BIGTREETECH-TMC2130-V3.0)
   - [Schematic](https://github.com/bigtreetech/BIGTREETECH-TMC2130-V3.0/blob/master/Hardware/BIGTREETECH%20TMC2130%20V3.0%20SCH.pdf)

**Config Item**
- **[step_pin](#step_pin)**
- **[direction_pin](#direction_pin)**
- **[disable_pin](#disable_pin)**
- <a name="cs_pin">**cs_pin:**
  - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (output)
  - Range: gpio or i2so
  - Default: NO_PIN
  - Details: Chip select pin. For independent mode each chip needs its own. For daisy chain mode, you should only define it on the motor with spi_index: 1
- <a name="spi_index">**spi_index:**
  - Type:  [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (output)
  - Range: -1 to 127
  - Default: -1
  - Details: For independent mode all must be -1 (default). For daisy chain mode they must be unique (see above). Start with index 1 and increment by 1 for the next motor. They need to be define in the order the chips are daisy chained together.
- <a name="r_sense_ohms">**r_sense_ohms:**
  - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
  - Range:  0.01 to 1.00
  - Default: 0.11
  - Details: This is the value of the current sense resistor used with the driver. This is needed to set the current. The values on plugin TMC2130 modules is usually 0.110 Ohm.
- <a name="run_amps">**run_amps:**
  - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
  - Range: 0.05 to 10.0
  - Default: 0.5
  - Details: This value sets the driver's output current when the driver is outputing steps.
- <a name="hold_amps">**hold_amps:**
  - Type:  [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#float)
  - Range: 0.05 to 10.0
  - Default: 0.5
  - Details: This value sets the driver's output current when the driver is not outputing steps.
- <a name="microsteps">**microsteps:**
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 1 to 256 (should be 1,2,4,8,16,32,64,128 or 256 )
  - Default: 16
  - Details: This sets the microstepping level.
- <a name="stallguard">**stallguard:**
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: -64 to 63
  - Default: 0
  - Details: Stallguard threshold level. A higher value makes stallGuard2 less sensitive and requires more torque to
indicate a stall. See datasheet for more details.
- <a name="stallguard_debug">**stallguard_debug:**
  - Type: Boolean
  - Default: false
  - Details: This turns on debugging information that can help you tune stallguard. It should not be left on during normal use.
- <a name="toff_disable">**toff_disable:**
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 0 to 15
  - Default: 0
  - Details: TOFF off time and driver enable. A value of 0 disables the driver. See the TMC2130 datasheet regarding this.
- <a name="toff_stealthchop">**toff_stealthchop:**
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range:  2 to 15
  - Default: 5
  - Details: TOFF in stealthchop mode. See the TMC2130 datasheet regarding this.
- <a name="toff_coolstep">**toff_coolstep:**
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range:  2 to 15
  - Default: 3
  - Details: TOFF in Coolstep mode. See the TMC2130 datasheet regarding this.
- <a name="run_mode">**run_mode:**
  - Type:  [Enumeration](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#enum)
  - Range: StealthChop, CoolStep or Stallguard
  - Default: StealthChop
  - Details: This is the mode it runs in. Valid values are Coolstep, Stallguard, & StealthChop
- <a name="homing_mode">**homing_mode:**
  - Type: [Enumeration](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#enum)
  - Range: StealthChop, CoolStep or Stallguard
  - Default: StealthChop
  - Details: This is the mode it runs in. Valid values are Coolstep, Stallguard, & StealthChop
- <a name="use_enable">**use_enable:**
  - Type: Boolean
  - Default: false
  - Details: This uses the soft enable feature of the chip. The enable is sent to the chip via the SPI.

<img src="https://github.com/bdring/FluidNC/wiki/images/tmc2130_current.png" width="300">

standard example

```yaml
  tmc_2130:
    cs_pin: gpio.17
    spi_index: -1
    r_sense_ohms: 0.110
    run_amps: 0.750
    hold_amps: 0.250
    microsteps: 32
    stallguard: 0
    stallguard_debug: false
    toff_disable: 0
    toff_stealthchop: 5
    toff_coolstep: 3
    run_mode: StealthChop
    homing_mode: StealthChop
    use_enable: false
    step_pin: gpio.12
    direction_pin: gpio.26
    disable_pin: NO_PIN
```

daisy chain example
```yaml
  x:  
    steps_per_mm: 800.000
    max_rate_mm_min: 5000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 300.000
    soft_limits: false
      tmc_2130:
        cs_pin: gpio.17
        spi_index: 1
        r_sense_ohms: 0.110
        run_amps: 0.750
        hold_amps: 0.750
        microsteps: 16
        stallguard: 0
        stallguard_debug: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: CoolStep
        homing_mode: CoolStep
        use_enable: true
        step_pin: gpio.12
        direction_pin: gpio.14
        disable_pin: NO_PIN

  y:
    steps_per_mm: 800.000
    max_rate_mm_min: 5000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 300.000
    soft_limits: false
    homing:
      cycle: 2
      positive_direction: false
      mpos_mm: 150.000
      feed_mm_per_min: 100.000
      seek_mm_per_min: 200.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: gpio.39
      hard_limits: true
      pulloff_mm: 1.000
      tmc_2130:
        spi_index: 2
        r_sense_ohms: 0.110
        run_amps: 0.750
        hold_amps: 0.750
        microsteps: 16
        stallguard: 0
        stallguard_debug: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: CoolStep
        homing_mode: CoolStep
        use_enable: true
        step_pin: gpio.27
        direction_pin: gpio.26
        disable_pin: NO_PIN

```

### tmc_5160

[Datasheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC5160A_Datasheet_Rev1.14.pdf)

- **[step_pin](#step_pin)**
- **[direction_pin](#direction_pin)**
- **[disable_pin](#disable_pin)**
- **[r_sense_ohms:](#r_sense_ohms)** For TMC5160 it is typically 0.075 Ohm.
- **[run_amps:](#run_amps)**
- **[hold_amps:](#hold_amps)**
- **[microsteps:](#microsteps)**
- **[toff_disable:](#toff_disable)**
- **[toff_stealthchop:](#toff_stealthchop)**
- **[use_enable:](#use_enable)**
- **[cs_pin:](#cs_pin)**
- **[spi_index:](#spi_index)**
- **[run_mode:](#run_mode)**
- **[homing_mode:](#homing_mode)**
- **[stallguard:](#stallguard)**
- **[stallguard_debug:](#stallguard_debug)**
- **[toff_coolstep:](#toff_coolstep)**
- **tpfd:**
  - Type: Integer
  - Range: 0 to 15
  - Default: 4
  - Details: Passive fast decay time for mid band resonance. See datasheet

```yaml
tmc_5160:
      step_pin: gpio.12
      direction_pin: gpio.14
      disable_pin: NO_PIN
      cs_pin: gpio.17
      r_sense_ohms: 0.050
      run_amps: 1.800
      hold_amps: 1.250
      microsteps: 8
      toff_disable: 0
      toff_stealthchop: 5
      use_enable: false
      run_mode: CoolStep
      homing_mode: CoolStep
      stallguard: 16
      stallguard_debug: false
      toff_coolstep: 3
      tpfd: 4
```

**Potentiometers** Many TMC5160 modules have potentiometers on them. The TMCStepper library we use sets TMC5160 chips in an *i_scale_analog" mode. This means the pot is used to scale that current value that is set digitally. You should turn these pots up to full or where they output 2.5V. This will allow you to use the full current range of the drivers.

Here is a chart for the current. Most modules use a 0.075Ohm resistor, so for those the maximum current is 3.1A

<img src="https://github.com/bdring/FluidNC/wiki/images/tmc5160_current.png" width="300">

## UART Controlled

## tmc_2209:

[Datasheet](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC2209_Datasheet_V103.pdf)

TMC2209 drivers need a step_pin and a direction_pin. They can either use an disable_pin: or enable via UART with a `use_enable: true` in the config file. 

You must define pins for the uart, but under the first motor.

```yaml
  x:
    steps_per_mm: 800.000
    max_rate_mm_per_min: 5000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 300.000
    soft_limits: false
    homing:
      cycle: 1
      positive_direction: false
      mpos_mm: 150.000
      feed_mm_per_min: 100.000
      seek_mm_per_min: 200.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: gpio.35
      limit_all_pin: NO_PIN
      hard_limits: false
      pulloff_mm: 1.000
      tmc_2209:
        uart:
          txd_pin: gpio.21
          rxd_pin: gpio.22
          rts_pin: NO_PIN
          cts_pin: NO_PIN
          baud: 115200
          mode: 8N1

        r_sense_ohms: 0.110
        run_amps: 0.500
        hold_amps: 0.500
        microsteps: 16
        stallguard: 0
        stallguard_debug: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step_pin: gpio.26
        direction_pin: gpio.27
        disable_pin: NO_PIN
```

### Design Notes

The Vcc on the stepstick modules is used as the I/O reference. It should be 3.3V when directly connected to ESP32s. The driver Vcc is generated internally from VMot, so these chip will not communicate unless the VMot is connected.

<img src="https://github.com/bdring/FluidNC/wiki/images/tmc2209_current.png" width="450">

## <a name="rc_servo">RC Servo

<img src="https://github.com/bdring/FluidNC/wiki/images/servo-samples.jpg" width="300">

RC Servos have an internal control system that allows them to move to a specific location based on a PWM signal. There are analog and digital versions of these. They both use the same PWM input, but the digital ones use a more advanced control system. They use the width of the pulse to determine where to move. One end of the travel usually uses a 1ms pulse width and the other end uses a 2ms pulse width. There is no standard on the rotation range of motion and many can use a slightly wider pulse width range. If the PWM signal is removed the servo can often be turned by hand.

The PWM frequency for analog servos is typically 50Hz. If you increase that it changes the control loop and could overheat the servo. Digital servos can use a higher frequency, but typically never higher than 200 Hz. The PWM signal is only sent when the motors are enabled. Set **idle_ms** to 255 if you want the signal to always be on.

FluidNC creates a virtual stepper motor for the axis. You give it the same motion parameters for speed, acceleration, etc. The servo will try to try map its range to the max_travel of the axis. If your servo is not rotating the correct direction with respect to the virtual axis, you can swap the min_pulse_us/max_pulse_us key values.

Like a normal axis, they operate in machine space. You can still place a work zero wherever you like. Soft limits can be used. Homing works a little differently. They do not use switches because they always know where they are. If you put them on a homing cycle, they will immediately move to the end of travel in the direction in the direction specified in the homing: section. To give them enough time to get there. A time of **max_travel: / speed:** will be given.

**Testing the RC Servo** In the startup messages you will see the range like **Axis Z (-5.000,0.000)**. Send **G53G0Z-5** and **G53G0Z0** to test that range.


**Config file keys**
 - <a name="output_pin">**output_pin:** 
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (output)
   - Range: gpio
   - Details: This is the output pin for the PWM signal
 - <a name="pwm_hz">**pwm_hz:**  
   - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
   - Range: 50 to 200
   - Details: This is the output pin for the PWM signalThis is the frequency for the PWM in Hz (default 50)
 - <a name="min_pulse_us">**min_pulse_us:**  
   - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
   - Range: 500 to 2500
   - Details: This is the output pin for the PWM signalThis is the pulse length at the lower end of the axis travel in microseconds (default 1000). 
 - <a name="min_pulse_us">**min_pulse_us:**  
   - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
   - Range: 500 to 2500
   - Details: This is the output pin for the PWM signalThis is the pulse length at the upper end of the axis travel in microseconds (default 2000). 

example
```yaml
    rc_servo:
      pwm_hz: 50
      output_pin: gpio.27
      min_pulse_us: 1000
      max_pulse_us: 2000
```
example with rotation reversed
```yaml
    rc_servo:
      pwm_hz: 60
      output_pin: gpio.27
      min_pulse_us: 2000
      max_pulse_us: 1000
```

##### RC Servo Tuning:

All servos have their own speed and acceleration. If you use faster motion values for the virtual axis than the servo can handle, it will not be able to follow accurately. FluidNC will not be able to detect this. You must experiment with values until you get the performance you like. The steps_per_mm key is used for the virtual axis. Most servos will only have 200-1000 units of accuracy across the entire range of motion. Double that higher end number and divide by the max_travel for the axis. Example: For a max_travel or 10mm, set you steps_per_mm to (2 * 1000 / 10) = 200 steps_per_mm.

##### **RC Servo Range**

Unlike stepper motors, RC servo have a fixed rotational range. That range is mapped to the machine coordinates using the max_travel, mpos_mm and homing direction config items ([more details here](https://github.com/bdring/FluidNC/wiki/FluidNC-Homing)). If you try to move outside the range the servo will stop at the end of travel, but the machine position will still increment. You can still jog the machine position outside the range, but the servo will not move until it is in the range. You can apply soft limits to the axis if you want to prevent this.

Here is a complete axis RC serv0 axis definition. In this case the travel is 5mm, the machine position after homing is 5mm, so the range is 0mm to 5mm. You can test the motion on this axis with the following gcode commands. I use G53 to make sure the motion is in machine coordinates, overriding any work offsets you may have created.

```
G53 G0 Z5
G53 G0 Z0
```

```yaml
z:
    steps_per_mm: 100
    max_rate_mm_per_min: 5000
    acceleration_mm_per_sec2: 100
    max_travel_mm: 5
    homing:
      cycle: 1
      mpos_mm: 0
      positive_direction: true

    motor0:
      rc_servo:
        pwm_hz: 50
        output_pin: gpio.27
        min_pulse_us: 1000
        max_pulse_us: 2000
```
## Solenoid

<img src="https://github.com/bdring/FluidNC/wiki/images/solenoid.png" width="200">

This lets an Solenoid act like an axis. It will be active when the machine position of the axis is above 0.0. This can be inverted with the **direction_invert:** value. If inverted, it will active at below 0.0.

When active the PWM will come on at the pull_percent value. After pull_ms time, it will change to the hold_percent value. This can be used to keep the coil cooler.

The feature runs on a 50ms update timer. The solenoid should react within 50ms of the position. The pull_ms also used that 50ms update resolution. The PWM can be inverted using the :low attribute on the output pin. This inverts the signal in case you need it. It is not used to invert the direction logic. 

The axis position still respects your speed and acceleration and other axis coordination. If you go from Z0 to Z5, it will activate as soon as it goes above 0. If you G0 from Z5 to Z0, it will not deactivate until it gets to Z0.

 - **[output_pin:](#output_pin)**
 - <a name="pwm_hz">**pwm_hz:**  
   - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
   - Range: 1000 to 100000
   - Details: This is the frequency for the PWM in Hz (default 1000)
 - <a name="off_percent">**off_percent:**
   - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#Float)
   - Range: 0 to 100
   - Default: 0.0
   - Details: This is the PWM duty when the solenoid is not active.
 - <a name="pull_percent">**pull_percent:**
   - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#Float)
   - Range: 0 to 100
   - Default: 100.0
   - Details: This is the PWM duty during the initial pull.
- <a name="hold_percent">**hold_percent:**
   - Type: [Float](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#Float)
   - Range: 0 to 100
   - Default: 75.0 
   - Details: This is the PWM duty during the hold phase.
 - <a name="pull_ms">**pull_ms:**
   - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#Integer)
   - Range: 0 to 3000
   - Default: 75.0
   - Details: Is the duration of the initial pull phase.

Example YAML

```yaml
  z:
    steps_per_mm: 100.000
    max_rate_mm_per_min: 5000.000
    acceleration_mm_per_sec2: 100.000
    max_travel_mm: 5.000
    soft_limits: false
    homing:
      cycle: 1
      positive_direction: true
      mpos_mm: 5.000
        
    motor0:
      solenoid:
        output_pin: gpio.26
        pwm_hz: 5000
        off_percent: 0.000
        pull_percent: 100.000
        hold_percent: 20.000
        pull_ms: 1000
        direction_invert: false

```

## Dynamixel Servo (Protocol 2)

<img src="https://github.com/bdring/FluidNC/wiki/images/XL430-W250.jpg" width="200">

This allows Dynamixel Servo motors to be used as axis motors. This document was written assuming XL430-250T servos were used, but other servo types that use [Robotis Protocol 2](https://emanual.robotis.com/docs/en/dxl/protocol2/) can probably be used (not tested). The servo's count range is mapped to the axis machine position (mpos) range. If your X axis servo has a count range from 0-4095, that would be mapped across the mpos range. If the range is 0-300 and you send G0X150 it will be told to go to count 2047.

**Servo setup** The servos must be setup with Dynamixel software first. The easiest way is to use the [Dynamixel Wizard](http://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_wizard2/) software. Here are the registers you probably want to set.

| Address       | Name              | Value       | Description     |
| ------------- | ----------------- | ----------- | --------------- |
| 7             | ID                | 1-253       | Must be unique  |
| 8             | Baud Rate         | 3 (1000000) |                 |
| 9             | Return Time Delay | 100         | Faster          |
| 24            | Moving Threshold  | 1           | Most Accurate   |
| 48 (optional) | Max Position      | 0-4095      | Limits rotation |
| 52 (optional) | Min Position      | 0-4095      | Limits rotation |

config values

- <a name="id">**id:** 
  - Type:  [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 
  - Details: Each must have a unique id
- **uart:** (only define for the first motor)
  - **baud:** This should match the programmed baud of the servos. 1000000 is recommended. 
- <a name="count_min">**count_min:** 
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 
  - Details: This is the location on the servo for the lower end of the mpos range
- <a name="count_max">**count_max:** 
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 
  - Details:  This is the location on the servo for the upper end of the mpos range.

**Direction reversal** Swap the count_min: and count_max: values.

**Homing** The servo will immediately go to the homing/mpos_mm location of the axis. 

**Enable** The servos will disable whenever the motors disable (see the idle_ms config value). When they are disabled, you can move them by hand and the mpos will track the movement.

Example config section 

```yaml
  x:
    steps_per_mm: 100.000
    max_rate_mm_per_min: 5000.000
    acceleration_mm_per_sec2: 50.000
    max_travel_mm: 300.000
    soft_limits: false
    homing:
      cycle: 2
      positive_direction: false
      mpos_mm: 0.000
      feed_mm_per_min: 100.000
      seek_mm_per_min: 200.000
      settle_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg_pin: NO_PIN
      limit_pos_pin: NO_PIN
      limit_all_pin: NO_PIN
      hard_limits: false
      pulloff_mm:1.000
      dynamixel2:
        id: 1
        uart:
          txd_pin: gpio.16
          rxd_pin: gpio.26
          rts_pin: gpio.4
          baud: 1000000
          mode: 8N1
        count_min: 1024
        count_max: 3072
```

 

## Unipolar Motors

