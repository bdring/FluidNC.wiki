# Requesting help for FluidNC

When you request help via Github issues or Discord we would like you to provide the following information.

### Controller Type

What controller hardware are you using? If it is a custom designed controller, please describe it.

### Boot Messages

When FluidNC boots, it sends out a bunch of messages that describe the firmware version and configuration. This is very helpful for someone trying to help you with your problem. The boot messages are sent to the the [USB/Serial](https://github.com/bdring/FluidNC/wiki/Serial-Port-Usage) port when FluidNC starts up. You cannot use the WebUI or other interfaces, because the boot process will be complete before you would be able to connect. Having a serial monitor ready when seeking support will save a lot of time. 

You can use the Arduino IDE Serial monitor or your favorite serial terminal to view these messages. There is a simple here that is specifically confiured to work with FluidNC.  You can click the reset button on the ESP32 module (preferred) or send **$Bye** via the serial monitor to force a reset to see the boot messages. It will look something like the text below. Please do not include any other text besides the [MSG .....] lines.

```
[MSG:INFO: FluidNC Ver 3.0 build 3.0]
[MSG:INFO: Compiled with ESP32 SDK:v3.3.4-432-g7a85334d8]
[MSG:INFO: Configuration file: tmc2209_huanyang.yml]
lots more...
```

You should look over the messages before requesting help. If you see errors (ERR) like `[MSG:ERR: Ignored key durection]`, you might notice that you spelled direction wrong in your config file. Also look for warnings (WARN). 

### Showing the config file.

You can display the config file as saved on the ESP32 with **$Localfs/Show=\<filename>** like **$Localfs/Show=config.yaml**

You can display the config as it is stored in the ESP32 RAM with **$Config/Dump** or **$CD**. The file in RAM will likely be different from the saved one if there are errors in your file and default values have been filled in.

### Settings

Send $S via the serial terminal to get all of your settings. The settings look like this.

```
$Config/Filename=tmc2209_huanyang.yml
$Message/Level=Info
$Report/Status=1
$Firmware/Build=
```

### Custom changes to FluidNC.

If you you made any code changes to FluidNC please tell us exactly what was changed and why.

### GCode

If the problem happens when you are sending gcode, please attach the gcode file and say what program generated the gcode.

### How are you interfacing with FluidNC

Please tell us if you are using a gcode sender, the WebUI, etc.

### Read the frequently asked questions page

[FluidNC FAQ](https://github.com/bdring/FluidNC/wiki/FluidNC-FAQ)

### Viewing Debug Text

FluidNC sends a lot of debugging messages that are filtered out by default. You can see them by setting **$Message/Level=Debug** The options are...

- None
- Error
- Warning
- Info
- Debug
- Verbose

Whatever level you select you will also see the lower level messages above that too. Info is the default level.

### Give a detailed description of the problem

Don't say "The X axis goes backwards". Say something like X axis moves normally with jogging, but goes the wrong way when I try to home it"

The version is shown at the top of the boot messages. You can also get a more detailed version with the **$I** command.

`[VER:FluidNC 3.0-main-8dd3f6a:]` This says version **3.0** from branch **main** and commit **8dd3f6a