# Spindles

FluidNC supports multiple spindles on one machine. Spindles can be controlled by different hardware interfaces like relays, PWM, DACs, or RS485 serial interfaces to VFDs. Lasers are treated as spindles. 

Each spindle is assigned a range of tool numbers. You change spindles by issuing the GCode command "M6 Tn", where n is the tool number. Tool numbers within the assigned range for a given spindle will activate that spindle - and the detailed number within the range could be used to select the specific tool on the spindle. This lets you have, for example, a single machine with an ATC spindle and a laser. A single GCode file could allow you to etch and cutout a part. Most CAM programs support tool numbers. You could also have a gantry with both a low-speed high-torque pulley spindle and also a high-speed direct drive spindle.


### 0-10V

0-10V control is designed for VFD type spindles that have a 0-10V control input. The signal out of FluidNC is PWM at the pin voltage (typically 3.3v). You must use an adapter to scale it to the voltage you need (typically 10V). The reason for this special case of PWM control is that the VFDs typically have a separate signal input for forward and reverse directions. 

### BESC

### DAC

### H2A

### Huanyang

### Laser

### NoSpindle

### Relay

This is like a PWM signal except that the pin will be full on for any speed above 0 that you select. PWM signals can quickly destroy a relay.

### YL620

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



