# User Outputs

 - <a name="analog0_pin">**analog0_pin:**
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin)
   - Range: gpio
   - Default: NO_PIN
   - Details: A PWM signal is output on this pin. It is controlled by the [M67 command](https://www.linuxcnc.org/docs/html/gcode/m-code.html#mcode:m67). **M67 E0 Q23.87** would turn on analog0 with a 23.87% percent duty cycle. **M67 E0 Q0** would turn off analog0.

- <a name="analog0_hz">**analog0_hz:** 
  - Type: [Integer](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#integer)
  - Range: 1 to 20000000
  - Default:
  - Details: The frequency of the PWM signal.

 - <a name="digital0_pin">**digital0_pin:**
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin)
   - Range: gpio
   - Default: NO_PIN
   - Details: The output is on this pin. It is controlled via [M62, M63, M64 and M65 commands](https://www.linuxcnc.org/docs/html/gcode/m-code.html#mcode:m62-m65). **M62 P0** Would turn digital0 pin on. **M63 P0** Would turn digital0 pin off.

Examples

```yaml
user_outputs:
  analog0_pin: gpio.13
  analog1_pin: NO_PIN
  analog2_pin: NO_PIN
  analog3_pin: NO_PIN
  analog0_hz: 5000
  analog1_hz: 5000
  analog2_hz: 5000
  analog3_hz: 5000
  digital0_pin: gpio.14
  digital1_pin: NO_PIN
  digital2_pin: NO_PIN
  digital3_pin: NO_PIN
```


```yaml
user_outputs:
  analog0_pin: NO_PIN
  analog1_pin: NO_PIN
  analog2_pin: NO_PIN
  analog3_pin: NO_PIN
  analog0_hz: 5000
  analog1_hz: 5000
  analog2_hz: 5000
  analog3_hz: 5000
  digital0_pin: gpio.26
  digital1_pin: gpio.4
  digital2_pin: gpio.16
  digital3_pin: gpio.27
```

