[FluidNC](https://github.com/bdring/FluidNC/wiki) is configured (adapted to a particular machine) at
run-time by reading a config file from the local (ESP32 flash) file system. 
The config file is a text file that contains a hierarchical
description of which machine features are present, the assignment
of controller pins to those features, and other parameters that
affect the machine behavior.

**Note:** There are still a few items in config.h file and require a recompile. These are rarely changed things and we are working incorporate as many as practical into the YAML file. 

The name of the config file is given by the setting **$Config/Filename**.  Its default value is "config.yaml",
but you can change it to another name.

### YAML File Spec

Our format is subset of [YAML](https://en.wikipedia.org/wiki/YAML). To keep the code small, only the features we need are used. Many standard YAML features cannot be used.

- Comments using `#` after a key value pair are not supported.
- Any key in a section that is not support will be ignored and will print an error on startup like `[MSG:ERR: Ignored key frodo]`
- Do not have any trailing whitespace after key values like blanks.
- The last line must have a line end, so have at least one blank line at the end of the file.

### Uploading

You can upload a config file over WiFi by using the file upload button in the ESP3D tab.

<img src="https://github.com/bdring/Grbl_Esp32/wiki/images/webui_localfs_upload_btn.png" width="400">

If you upload a file named "config.yaml" into the root folder of the local file system,
FluidNC will use it with no additional setup required.  If you want to use a different name, you will have to change the
**$Config/Filename** setting to the new name. Example: **$Config/Filename=my_machine.yaml**.

PlatformIO can upload files to the ESP32. Run `pio run -t uploadfs` from a PlatformIO terminal. That will transfer all file from the FluidNC/data folder to the root folder of the ESP32. **Note:** This will erase the files on the local file system of the ESP32 and replace them with the FluidNC/data folder.

### Error Handling

If critical errors occurs when processing the config file, FluidNC will force a restart and fall back to a rudimentary "safe" configuration so you
can interact with the system to fix problems. Note: Other bugs, etc, that cause a restart could accidentally trigger Fluid to load a safe configuration.
Critical errors typically occur if you have a correct YAML key, but the value of that key is not valid. 

Look at the data on the serial port for clues to what happened.

```
[MSG:ERR: Configuration parse error: Expected a float value like 123.456 @ 1:8 near : 1.000foo]
Guru Meditation Error: Core  1 panic'ed (LoadProhibited). Exception was unhandled.
Core 1 register dump:
PC      : 0x400f710c  PS      : 0x00060f30  A0      : 0x800da284  A1      : 0x3ffb1f20
A2      : 0x3ffc1a64  A3      : 0x3f4044f0  A4      : 0x3ffb30f4  A5      : 0x00000000
...
```

This shows that a float value was expected, but it read **1.000foo**. Look for that value in your config file and fix it. Trailing spaces can also cause errors.

Be sure to look at the rest of the boot messages, well above the crash point. You may see some [MSG:ERR...] messages about other things that could be contributing to the crash. 

There can also be errors in your config file that are ignored. 

here is a snippet of the config file.
```yaml
    motor0:
      limit_pos: gpio.17:low:pu
      hard_limits: false
      pulloff: 1.000
      badkey: 15
      stepstick:
        direction: gpio.14
        step: gpio.12
        pulloff: 1.00
```
Here are the errors
```
[MSG:ERR: Ignored key badkey]
[MSG:ERR: Ignored key pulloff]
```
- **badkey** is not a valid key
- **pulloff** is a valid key under motors, but not under stepstick 

Look for warning as well. These are errors that are non critical. 

```
[MSG:WARN:     min_pulse_us value 600 constrained to range (750,2200)]
[MSG:WARN:     RC Servo disabled: No output pin]
```

The first warning says a value was out of range and temporarily moved into the range. You should correct the value in your file.

The second warning lists a feature that was disabled because of a bad or missing pin assignment. You need to fix this to use the function.

### Live Changes (Tuning)

Many config values can be set when the firmware is running. This is typically done when tuning a machine. For example: If you are trying to determine the best acceleration for an axis, you might try out a few values to see what works best.

Some features cannot be changed when running. They only take effect a startup. These are features like pin definitions. You must edit the YAML file to change those.

To view the current value of the setting send $ plus the entire YAML hierarchy for that setting.  For example send **$axes/x/steps_per_mm** to see that value. You can see any branch of the hierarchy by sending the hierarchy for that section. For example, to see everything about the x axis send **$axes/x**.

To change settings you send a $ command that is the entire YAML hierarchy for that setting. For example send **$axes/x/steps_per_mm=800** to change the x axis resolution. The changes only affect the values in volatile memory. You must change the YAML file if you want the changes to be permanent. If you send the **$Config/Dump** (or **$CD**) command you can see the complete definition in memory.

The order of the keys in the file are not important as long as the hierarchy is respected. The file will be displayed or saved in the order FluidNC stores it in memory. Therefore, the saved file may not look like the original file you created. Any keys that were ignored will not be saved. Any keys that you omitted, but have defaults will be added to the file.

### Saving Live Changes

The $CD command can also save changes to a file. $CD=<filename> saves the current config to the file name specified. If you specify a new filename you should change your $Config/Filename to that file.

Be sure there is enough room for the file before saving. The ESP32 does not have a lot of space. It can only hold 2-3 YAML files at a time. Check the free space before saving with a **$localfs/list** command. 

### Units

All units of length are in mm. All feed rates are in mm/min. All durations will be specified at the end of the keyword name (example: the units for key **delay_ms:** are milliseconds) . For integer numbers you should not include a decimal point. For floating point values, you must include a decimal point.

### Default values

Most keys have default values. For pins this is usually NO_PIN. If you are not using a pin like an enable on a spindle, you do not have to specify it in your YAML file. If you do a $CD (config dump) you will see all the keys, even if you did not specify them in your YAML file.


### Example config.yaml

```yaml
board: ESP32 Dev Controller V4
name: ESP32 Dev Controller V4

stepping:
  engine: RMT
  idle_ms: 250
  dir_delay_us: 1
  pulse_us: 2
  disable_delay_us: 0

axes:
  shared_stepper_disable: gpio.13
  x:
    steps_per_mm: 800
    max_rate: 2000
    acceleration: 25
    max_travel: 1000
    soft_limits: false
    homing:
      cycle: 2
      positive_direction: false
      mpos: 10.000
      feed_rate: 50.000
      seek_rate: 200.000
      debounce_ms: 500
      seek_scaler: 1.100
      feed_scaler: 5.000

    motor0:      
      limit_neg: gpio.17:low:pu
      limit_pos: no_pin
      limit_all: no_pin
      hard_limits: false
      pulloff: 1.000

      stepstick:
        step: gpio.12
        direction: gpio.14
        disable: NO_PIN
        ms1: NO_PIN
        ms2: NO_PIN
        ms3: NO_PIN
        reset: NO_PIN

    motor1:
      null_motor:

  y:
    steps_per_mm: 800
    max_rate: 2000
    acceleration: 25
    max_travel: 1000
    soft_limits: false
    homing:
      cycle: 2
      positive_direction: false
      mpos: 10.000
      feed_rate: 50.000
      seek_rate: 600.000
      debounce_ms: 500
      seek_scaler: 1.100
      feed_scaler: 5.000

    motor0:      
        limit_neg: gpio.4:low:pu
        limit_pos: no_pin
        limit_all: no_pin
        hard_limits: false
        pulloff: 1.000

      stepstick:
        step: gpio.26
        direction: gpio.15
        disable: NO_PIN
        ms1: NO_PIN
        ms2: NO_PIN
        ms3: NO_PIN
        reset: NO_PIN

    motor1:
      null_motor:

  z:
    steps_per_mm: 800
    max_rate: 2000
    acceleration: 25
    max_travel: 1000
    soft_limits: false
    homing:
      cycle: 1
      positive_direction: true
      mpos: 10.000
      feed_rate: 30.000
      seek_rate: 300.000
      debounce_ms: 500
      seek_scaler: 1.100
      feed_scaler: 2.000

    motor0:
      limit_neg: gpio.16:low:pu
      limit_pos: no_pin
      limit_all: no_pin
      hard_limits: true
      pulloff: 1.000

      stepstick:
        step: gpio.27
        direction: gpio.33
        disable: NO_PIN
        ms1: NO_PIN
        ms2: NO_PIN
        ms3: NO_PIN
        reset: NO_PIN

    motor1:
      null_motor:

  a:
    steps_per_mm: 320
    max_rate: 1000
    acceleration: 25
    max_travel: 200
    soft_limits: false
    motor0:
      null_motor:

    motor1:
      null_motor:

  b:
    steps_per_mm: 320
    max_rate: 1000
    acceleration: 25
    max_travel: 200
    soft_limits: false
    motor0:
      null_motor:

    motor1:
      null_motor:

  c:
    steps_per_mm: 320
    max_rate: 1000
    acceleration: 25
    max_travel: 200
    soft_limits: false
    motor0:
      null_motor:

    motor1:
      null_motor:

spi:
  cs: gpio.5
  miso: gpio.19
  mosi: gpio.23
  sck: gpio.18

control:
  safety_door: NO_PIN
  reset: NO_PIN
  feed_hold: NO_PIN
  cycle_start: NO_PIN
  macro0: NO_PIN
  macro1: NO_PIN
  macro2: NO_PIN
  macro3: NO_PIN

coolant:
  flood: NO_PIN
  mist: NO_PIN
  delay_ms: 0

probe:
  pin: gpio.32:low:pu
  check_mode_start: true

comms:
  telnet_enable: true
  telnet_port: 23
  http_enable: true
  http_port: 80
  hostname: fluidnc
  wifi_ap:
    ssid: FluidNC
    ip_address: 10.0.0.1
    gateway: 10.0.0.1
    netmask: 255.255.0.0
    dhcp: true
    channel: 1

  wifi_sta:
    ssid: FluidNC
    ip_address: 10.0.0.1
    gateway: 10.0.0.1
    netmask: 255.255.0.0
    dhcp: true

macros:
  n0:
  n1:
  macro0:
  macro1:
  macro2:
  macro3:

user_outputs:
  analog0: NO_PIN
  analog1: NO_PIN
  analog2: NO_PIN
  analog3: NO_PIN
  analog_frequency0: 5000
  analog_frequency1: 5000
  analog_frequency2: 5000
  analog_frequency3: 5000
  digital0: NO_PIN
  digital1: NO_PIN
  digital2: NO_PIN
  digital3: NO_PIN

sdcard:
  card_detect: NO_PIN

software_debounce_ms: 0
laser_mode: false
arc_tolerance: 0.002
junction_deviation: 0.010
verbose_errors: false
report_inches: false
homing_init_lock: false
enable_parking_override_control: false
deactivate_parking_upon_init: false
check_limits_at_init: true
limits_two_switches_on_axis: false
disable_laser_during_hold: true
use_line_numbers: false

PWM:
  pwm_freq: 5000
  output_pin: gpio.2:low
  enable_pin: gpio.21
  direction_pin: NO_PIN
  disable_with_zero_speed: false
  zero_speed_with_disable: true
  spinup_ms: 1000
  spindown_ms: 1000
  tool: 0
  speeds: 0=0.000% 1000=100.000%

```

There is also a folder of example configs in the root folder of the repo.

### Global Items

Global items are at the top of the hierachy. More info of them is here (coming soon)

### Axes


### Configuring GPIO

You must assign a pin number and attributes to each pin used in your configuration. FluidNC will know the basic input vs. output requirement based the the feature it is assigned to. For example, it knows that GPIO assigned to a limit switch will always be an input. There are a few attributes for each type of pin. Each attribute has a default state, so they are all optional. Each attribute is preceded with a colon. They can be used in any order. They are not case sensitive. For consistency, ease of reading and reduction of scolding, we recommend using lowercase.

#### Pin Numbers

There are currently two types of pins that can be used, **gpio** and **i2so**. You specify a pin with the type, followed by a period, followed by the pin number. For example, **gpio.14** or **i2so.24**

-  **gpio** These are native ESP32 pins. There are quite flexible and can be used for most features.
- **i2so** These are on external I2S chips. They are output only and cannot be used for advanced things like PWM. They are only available on controller hardware that implements them, like the 6 Pack.

### Input Pin Attributes

- **Active state** Each input feature has an active state. For example, the active state of a switch would be when the switch is pushed. Depending on your switch type and wiring the switch may be connecting a low voltage (ground) or a logic high voltage to the CPU when the switch is pushed. You specify this in your configuration with the **high** or **low** attribute. Examples: **gpio:14:high** or **gpio.14:low** It will use the default of **high** if it is not specified.
-  **Pulling resistor** You can add a pull-up or pull-down resistor to input pins. This is done with the **pu** (pull-up) or **pd** (pull-down) attribute. Examples: **gpio.14:high:pd** or  **gpio.14:low:pu**. The default is no pulling resistor. The pin will be floating unless you have an external circuit that pulls it one way or the other.

### Output Pin Attributes

- Active state Each output feature has an active state. This usually means the feature is on. Depending on your circuitry, a low or high output signal will turn on the feature. You specify this in your configuration with the **high** or **low** attribute. Examples: **gpio:14:high** or **gpio.14:low** It will is the default of **high** if it is not specified

### PWMSpindle

```yaml
PWM:
  speeds: 0=0% 0=10% 1000=30% 10000=100%
  invert_pwm: false
  output_pin: gpio.2
  enable_pin: gpio.22
  direction_pin: NO_PIN
  enable_off_with_zero_speed: false
  spinup_delay_ms: 0
  spindown_delay_ms: 0
```
For speeds, see [Spindle Speed Mapping](Spindle-Speed-Mapping)