# Frequently Asked Question

**I am seeing keys ignored related to Wifi and/or Bluetooth**

If you see something like `[MSG:ERR: Ignored key wifi_ap]`, it is probably because the firmware you were using was not compiled for the "radio" you need. [See this on compiling](https://github.com/bdring/FluidNC/wiki/FluidNC-Compiling#compile-time-options).