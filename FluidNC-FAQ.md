# Frequently Asked Questions

### Is there an easy way convert from Grbl_ESP32?

Yes, create a [new issue at the Grbl_ESP32 repo](https://github.com/bdring/Grbl_Esp32/issues/new/choose). Select the translate template and follow the instructions. Behind the scenes, a magic robot will create a config file based on your machine definition file. It will be returned as a reply to your issue.

FluidNC has a lot more features that cannot be set from Grbl_ESP32 information alone. Those will be added in a default state. Read through the created file to see if you want to change any of the defaults.

###  When loading firmware, I get a message like `Connecting .....___.....____.....` and it eventually times out.

The programming application needs to reboot the ESP32 while gpio.2 is in a low state to put it in bootloader mode. The USB/Serial control pins normally do this on well designed hardware. Some hardware, especially older dev kits, have trouble holding the boot pin in the low state long enough. You might also have circuitry tied to that pin that is holding it in the wrong state.

Most dev kit modules also have a boot button connected to gpio.2. If you hold this down while the ESP32 reboots, then release it it when you see the `Connecting .....___`. It will usually fix the problem. 

Some poorly designed hardware cannot reboot the ESP32. If this is the case you should hold the boot button, click the reset button (often labeled EN) and then release the boot button when you see the `Connecting .....___`

If the above ideas do not help and you are using a removable module, try programming the module with it removed from the controller.

This is not an issue with our firmware or install scripts. Please don't vent your frustration on us. contact the supplier of your part.

### How do I invert a pin state?

The are no longer settings to invert pins. This is done at the pin assignment using the **:high** or **:low** attribute. The default is **:high**.

For switches if your pin is defined as **gpio.32** or **gpio.32:high**, change it to **gpio.32:low** to invert it. If it is defined as **gpio.32:low**, change it to **gpio.32:high**.

This works the same for output pins. If your mist pin is working backwards, flip the **:high** **:low** attribute. A motor direction pin is another example. If your motor is running the wrong flip the high/low attribute on the direction pin.

This also works for PWM signals. If you want an inverted PWM signal, flip the high/low attribute.

[See this wiki page](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins).

### Why do I get this error: I2SO bus must be configured for this stepping type.

If you use any I2SO pins you must have a valid i2so: section in your config file. This is a fatal error and will cause the ESP32 to reboot with a default configuration.

### Why am I loosing the USB connection

The firmware and ESP32 CPU have virtually nothing to do with that. We can only suggest good wiring practices. [See this page for more](https://github.com/bdring/FluidNC/wiki/Serial-Port-Usage#troubleshooting)

### Why do I see 2 "ok" responses when I send serial port commands?

All commands sent must be terminated with a carriage return (CR) or a line feed (LF) character. Your serial port terminal will add this when you press the enter key. You should be able to set whether it sends a CR, LF or both when the enter key is pressed. Ideally it is either a single CR or LF. If it sends both, FluidNC will assume it received 2 commands. One with some command and one empty one. It will ok both of them. It is ok to operate this way.

### Motor Moves Erratically

Check the wiring. If a motor stutters, moves in random directions or is very weak, that is the **classic symptom** for one of the 4 motor wires not having a good connection. Only one of the 2 coils is being used.

### Motors don't move

It could be related to the disable pin being in the wrong state. Set **$/stepping/idle_ms=255**. And reboot your controller. This will make sure the motors always stay enabled. Are the motors locked (difficult to move by hand) in idle. If not, change the high low attribute on the disable pin. Reboot and try again. [See this page for details on pin attributes](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#output-pin-attributes). 

### Machine Space (Mpos)

Having trouble understanding machine space, [see this page](https://github.com/bdring/FluidNC/wiki/Machine-Space-and-Homing). 

### It crashes when the Wifi starts.

There is a big power spike when the radios turn on. This can cause a crash if the 3.3V cannot handle the spike. Try adding some capacitance between 3.3V and ground. Typically it is around 47uF. See if 100uF helps.

### Special Character Issue

The Grbl protocol requires some characters to do certain functions immediately regardless of the context. This includes the '?', '!', and '~' characters. The '?' character, for example, requests the current status. If you try to use this character when setting a password, it will use the character to get status instead. If you try to set the password to "Hello?World", it will set it to "HelloWorld" and send status.

This happens on the serial, Bluetooth and telnet connections. You **can** use these characters in WebUI fields. To set the password listed above, create an AP connection and use the WebUI to set the password. Then return to a STA mode.

You can also escape the special characters in serial, BT and telnet...
- ! - %21
- ? - %3F
- ~ - %75

and the escape character % must itself be escaped:

- % - %25

(This encoding is the same that as used on the web for URIs/URLs.)

### Ignored config file items

If you get a message like **WARN: Ignored key \<keyname\>** it means that the name of the key is wrong or it is in the wrong place. It may be a valid key name, but if it is not under the right section with the proper indent level it will be ignored. Check the spelling, location and indent of the key in the message.

### Config file warning: \<Pin\> does not support \<something\>

The ESP32 pins are quite flexible but some have restrictions. If you get a warning like  like "[MSG:WARN: gpio.34 does not support :pu attribute]" it means you are asking a pin to do something it cannot do. In the example the pin does not support the pull up attribute. You can [see this page](https://github.com/bdring/FluidNC/wiki/ESP32-Pin-Reference) to details of the ESP32 pins.

I2SO expansion pins are very restricted and can only do digital (On/Off) output. 