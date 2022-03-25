
Many features of FluidNC use UARTs. These are used for spindle VFDs (RS485), displays, motor drivers, etc. They are specified under the config sections for those items in a standardized format.

**Note:"" The primary USB/Serial configuration uses UART0 and the parameters are compiled as part of the firmware and cannot be modified via the config file.

Here is a typical config file section with a UART.

```yaml
Huanyang:
  uart:
    txd_pin: gpio.26
    rxd_pin: gpio.16
    rts_pin: gpio.4
    cts_pin: NO_PIN
    baud: 9600
    mode: 8N1
```

 - **txd_pin**
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin). It must be a native ESP32 pin
   - Default: NO_PIN
 - **rdx_pin**
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin). It must be a native ESP32 pin
   - Default: NO_PIN
 - **rts_pin**
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin). It must be a native ESP32 pin
   - Default: NO_PIN
 - **cts_pin**
   - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin). It must be a native ESP32 pin
   - Default: NO_PIN
 - **baud**
   - Type: [Unsigned Integer 32-bit](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#uint32_t)
   - Range: 2400-4000000
   - Default: 115200
 - **mode**
   - Type: [UartData](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#uart)
   - Default: N81
