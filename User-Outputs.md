# User Outputs


  - **analog0_pin:** This must be a pin capable of native PWM output. It is controlled by the M67 command. **M67 E0 Q23.87** would turn on analog0 with a 23.87% percent duty cycle. 
  - **analog0_hz:** This is the PWM frequency for the associated analog output.
  - **digital0_pin:** This must be a pin capable of digital output. It is controlled via M62, M63, M64 and M65 commands. Each requires a P term. 
     - **M62 P0** Would turn digital0 pin on.
     - **M63 P0** Would turn digital0 pin off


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

