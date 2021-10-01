# FluidNC Motor Setup

## Status

This document is incomplete and evolving daily.

 - [Standard Stepper](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#standard_stepper) (Includes external drivers)
 - [StepStick](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#stepstick) (standard plug in modules)
 - [Trinamic SPI](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#spi-controlled-tmc2130-and-tmc5160)
 - [Trinamic UART](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#uart-controlled)
 - [RC Servo](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#rc-servo)
 - [Dynamixel Servo](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#dynamixel-servo)
 - [Unipolar](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup/#unipolar-motors)

# Common Settings

## stepping:

This is an important section for the motors. 

- **engine:** This is the method the steps are generated in firmware. The supports types are **RMT**, **TIMED**, **I2SO_STATIC** and **I2SO_STREAM**. RMT only works with native ESP32 gpio pins. The I2S types only work with I2SO pins. TIMED is not very efficient and is typically not used.  All of your step pins must be compatible with the stepping/engine type you use.
- **idle_ms:** If this value is 0-254, the disable pin signals will activated that many milliseconds after the the last step is completed. 255 means the motors will stay enabled. Most people would typically use 255. You can manually disable the motors with the $MD command.
- **pulse_us:** This is the duration of the step pulse.
- **dir_delay_us:** This is the delay needed between a direction change and a step pulse. Many drivers do not need a delay here.
- **disable_delay_ms:** Some motors need a delay from when they are enabled to when they can take the first step.

config file example

```yaml
stepping:
  engine: I2S_static
  idle_ms: 250
  pulse_us: 2
  dir_delay_us: 1
  disable_delay_us: 0
```   

## standard_stepper:

<img src="images/external_driver.png" width="300">

Use this one for external drivers or when only step direction and enable are needed.

example

```yaml
    motor0:
      standard_stepper:
        step: I2SO.5
        direction: I2SO.4
        disable: gpio.16:low
```

See this page for [important information step pulse timing](https://github.com/bdring/FluidNC/wiki/External-Stepper-Motor-Drivers)

## stepstick:

- step 
- direction
- disable: This is used if your controller uses individual disable pins for each driver. Most basic controllers use a common disable pin for all drivers and that is set elsewherew in the config file.
- ms1: This is used to set a voltage to the MS1 pin of the stepstick driver socket. You should specify the active state. This is the state that the pin will be set to. This is typically used to set the microstepping level. Most basic controllers do not route this pin to the controller and use a jumper instead. Example **ms3: i2so.3:high**
- ms2: see MS1
- ms3: see MS1
- reset: 

example

```yaml
    motor0:
      stepstick:
        step: I2SO.5
        direction: I2SO.4
        disable: gpio.16:low
        ms1: NO_PIN
        ms2: NO_PIN
        ms3: I2SO.6
        reset: NO_PIN
```

# Trinamic Drivers

## SPI Controlled (TMC2130 and TMC5160)

SPI controlled drivers use [SPI](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface) (Serial Peripheral Interface) to directly control the features and modes of the driver. SPI has 2 modes, independent and daisy chain mode. This depends on how the SPI is wired on the controller.

<img src="images/SPI_normal.png" width="300"> daisy chain <img src="images/spi_daisy_chain.png" width="300">

For independent mode each driver needs its own **cs:** pin. They do not use an **index:**, so each index should be set to -1.

In daisy chain mode they all use the same **cs:** pin, but each requires it's own **index:**. The index is a number from 1 to how many drivers you have. The index indicates the position of the driver on the SPI daisy chain. You must set the index based on the PCB design and axis letter order. 

## tmc_2130

- **cs:** Chip select pin. For independent mode each chip needs its own. For daisy chain mode, you should only define it on the motor with spi_index: 1
- **spi_index:** For independent mode all must be -1 (default). For daisy chain mode they must be unique (see above). Start with index 1 and increment by 1 for the next motor. They need to be define in the order the chips are daisy chained together.
- **r_sense:** This is the value of the current sense resistor used with the driver. This is needed to set the current. The values on plug in TMC2130 modules is usually 0.110
- **use_enable:** This uses the soft enable feature of the chip. The enable is sent to the chip via the SPI.

standard example

```yaml
  tmc_2130:
    cs: gpio.17
    spi_index: -1
    r_sense: 0.110
    run_current: 0.250
    hold_current: 0.250
    microsteps: 32
    stallguard: 0
    stallguardDebugMode: false
    toff_disable: 0
    toff_stealthchop: 5
    toff_coolstep: 3
    run_mode: StealthChop
    homing_mode: StealthChop
    use_enable: false
    step: gpio.12
    direction: gpio.26
    disable: NO_PIN
```

daisy chain example
```yaml
axes:
  shared_stepper_disable: NO_PIN
  x:
    steps_per_mm: 800.000
    max_rate: 5000.000
    acceleration: 100.000
    max_travel: 300.000
    soft_limits: false
    homing:
      cycle: 2
      positive_direction: false
      mpos: 150.000
      feed_rate: 100.000
      seek_rate: 200.000
      debounce_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg: NO_PIN
      limit_pos: NO_PIN
      limit_all: gpio.36
      hard_limits: true
      pulloff: 1.000
      tmc_2130:
        cs: gpio.17
        spi_index: 1
        r_sense: 0.110
        run_current: 0.750
        hold_current: 0.750
        microsteps: 16
        stallguard: 0
        stallguardDebugMode: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: CoolStep
        homing_mode: CoolStep
        use_enable: true
        step: gpio.12
        direction: gpio.14
        disable: NO_PIN

  y:
    steps_per_mm: 800.000
    max_rate: 5000.000
    acceleration: 100.000
    max_travel: 300.000
    soft_limits: false
    homing:
      cycle: 2
      positive_direction: false
      mpos: 150.000
      feed_rate: 100.000
      seek_rate: 200.000
      debounce_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg: NO_PIN
      limit_pos: NO_PIN
      limit_all: gpio.39
      hard_limits: true
      pulloff: 1.000
      tmc_2130:
        spi_index: 2
        r_sense: 0.110
        run_current: 0.750
        hold_current: 0.750
        microsteps: 16
        stallguard: 0
        stallguardDebugMode: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: CoolStep
        homing_mode: CoolStep
        use_enable: true
        step: gpio.27
        direction: gpio.26
        disable: NO_PIN

```

## UART Controlled

## tmc_2209:

Only put **uart:** under the first motor.

```yaml
  x:
    steps_per_mm: 800.000
    max_rate: 5000.000
    acceleration: 100.000
    max_travel: 300.000
    soft_limits: false
    homing:
      cycle: 1
      positive_direction: false
      mpos: 150.000
      feed_rate: 100.000
      seek_rate: 200.000
      debounce_ms: 500
      seek_scaler: 1.100
      feed_scaler: 1.100

    motor0:
      limit_neg: NO_PIN
      limit_pos: gpio.35
      limit_all: NO_PIN
      hard_limits: false
      pulloff: 1.000
      tmc_2209:
        uart:
          txd_pin: gpio.21
          rxd_pin: gpio.22
          rts_pin: NO_PIN
          cts_pin: NO_PIN
          baud: 115200
          mode: 8N1

        r_sense: 0.110
        run_current: 0.500
        hold_current: 0.500
        microsteps: 16
        stallguard: 0
        stallguardDebugMode: false
        toff_disable: 0
        toff_stealthchop: 5
        toff_coolstep: 3
        run_mode: StealthChop
        homing_mode: StealthChop
        use_enable: false
        step: gpio.26
        direction: gpio.27
        disable: NO_PIN
```
 
## RC Servo

<img src="images/servo-samples.jpg" width="300">

RC Servos have an internal control system that allows them to move to a specific location based on a PWM signal. There are analog and digital versions of these. They both use the same PWM input, but the digital ones use a more advanced control system. They use the width of the pulse to determine where to move. One end of the travel usually uses a 1ms pulse width and the other end uses a 2ms pulse width. There is no standard on the rotation range of motion and many can use a slightly wider pulse width range. If the PWM signal is removed the servo can often be turned by hand.

The PWM frequency for analog servos is typically 50Hz. If you increase that it changes the control loop and could overheat the servo. Digital servos can use a higher frequency, but typically never higher than 200 Hz.

FluidNC creates a virtual stepper motor for the axis. You give it the same motion parameters for speed, acceleration, etc. The servo will try to try map its range to the max_travel of the axis. If your servo is not rotating the correct direction with respect to the virtual axis, you can swap the min_pulse_us/max_pulse_us key values.

Like a normal axis, they operate in machine space. You can still place a work zero wherever you like. Soft limits can be used. Homing works a little differently. They do not use switches because they always know where they are. If you put them on a homing cycle, they will immediately move to the end of travel in the direction in the direction specified in the homing: section. To give them enough time to get there. A time of **max_travel: / speed:** will be given.

**Config file keys**
 - **output_pin:** This is the output pin for the PWM signal
 - **pwm_freq:** This is the frequency for the PWM in Hz (default 50)
 - **min_pulse_us:** This is the pulse length at the lower end of the axis travel in microseconds (default 1000). 
 - **max_pulse_us:** This is the pulse length at the upper end of the axis travel in microseconds (default 2000). 

example
```yaml
    rc_servo:
      pwm_freq: 50
      output_pin: gpio.27
      min_pulse_us: 1000
      max_pulse_us: 2000
```
example with rotation reversed
```yaml
    rc_servo:
      pwm_freq: 60
      output_pin: gpio.27
      min_pulse_us: 2000
      max_pulse_us: 1000
```

**RC Servo Tuning**:

All servos have their own speed and acceleration. If you use faster motion values for the virtual axis than the servo can handle, it will not be able to follow accurately. FluidNC will not be able to detect this. You must experiment with values until you get the performance you like. The steps_per_mm key is used for the virtual axis. Most servos will only have 200-1000 units of accuracy across the entire range of motion. Double that higher end number and divide by the max_travel for the axis. Example: For a max_travel or 10mm, set you steps_per_mm to (2 * 1000 / 10) = 200 steps_per_mm.

## Dynamixel Servo

## Unipolar Motors

