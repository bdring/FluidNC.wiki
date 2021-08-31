# Frequently Asked Questions

**Why are my keys ignored that are related to Wifi and/or Bluetooth**

If you see something like `[MSG:ERR: Ignored key wifi_ap]`, it is probably because the firmware you are using was not compiled for the "radio" you need. [See this on compiling](https://github.com/bdring/FluidNC/wiki/FluidNC-Compiling#compile-time-options).

**How do I invert a pin state?**

The are no longer settings to invert pins. This is done at the pin assignment using the **:high** or **:low** attribute. The default is **:high**.

For switches if your pin is defined as **gpio.32** or *gpio.32:high**, change it to **gpio.32:low** to invert it. If it is defined as **gpio.32:low**, change it to **gpio.32:high**.

This works the same for output pins. If your mist pin is working backwards, flip the **:high** **:low** attribute.

This also works for PWM signals.

[See this wiki page](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins).