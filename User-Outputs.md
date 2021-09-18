# User Outputs


  - **analog0:** This must be a pin capable of native PWM output. It is controlled by the M67. **M67 E0 Q23.87** would turn on analog0 with a 23.87% percent duty cycle. 
  - **analog_frequency0:** This is the PWM frequency for the associated analog output.
  - **digital0:** This must be a pin capable of digital output. It is controlled via M62, M63, M64 and M65 commands. Each requires a P term. **M62 P0** would turn on the digital0 pin.


```yaml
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
```

