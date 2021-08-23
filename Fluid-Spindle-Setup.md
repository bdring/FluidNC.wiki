# Spindles

FluidNC supports multiple spindles on one machine. Spindles can be controlled by different hardware interfaces like relays, PWM, DACs, or RS485 serial interfaces to VFDs. Lasers are treated as spindles. 

Each spindle is assigned a range of tool numbers. You change spindles by issuing the GCode command "M6 Tn", where n is the tool number. Tool numbers within the assigned range for a given spindle will activate that spindle - and the detailed number within the range could be used to select the specific tool on the spindle. This lets you have, for example, a single machine with an ATC spindle and a laser. A single GCode file could allow you to etch and cutout a part. Most CAM programs support tool numbers. You could also have a gantry with both a low-speed high-torque pulley spindle and also a high-speed direct drive spindle.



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
  tool: 0
```



