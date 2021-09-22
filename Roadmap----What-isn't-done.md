#### Soon

- Bluetooth
- Trinamic SPI in daisy chain mode
- Dynamixel Servos
- Unipolar Motors
- CoreXY (any kinematics)
- OLED Display

#### Future

- Backlash compensation
- Add alternative ways to upload a config file (serial, sd transfer, etc)
- THC Spindle - Plasma cutter torch height control
- Solenoid motor for pen lift, etc

## Detail

### Solenoid Motor

It would do a pull wait and hold when the machine coordinate for the desired axis is above zero. [Discord Post](https://discord.com/channels/780079161460916227/882732763126583326/889976588316319774)

```yaml
  solenoid:
    peak: 100.00
    peak_ms: 100
    hold: 60.0
    pwm_freq: 25000
```


