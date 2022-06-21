# FluidNC Commands and Settings

FluidNC commands and setting use a $<text> format. They can only be used in idle mode.

Commands are used for actions (like homing or disabling motors) or retrieve information (like gcode offsets). You can get a complete list of them with the **$CMD** command. Many commands have a full name format as well as a shorter version. Like $Gcode/Mode and $G. All standard Grbl $ commands are supported.

**Note:** Details for each command will be added as time permits

### Commands



| Full Command              | Shortcut |                                                              |
| ------------------------- | -------- | ------------------------------------------------------------ |
| <a name="start_message">$Start/Message            |          | This sets the start message. Some Grbl Gcode senders expect a very specific value and revision, so this allows you to set to whatever you want. <br /><br />Accepts these substitution sequences:<br />\V - expands to version info like: 3.4<br />\B - expands to build info like: v3.4.6 (Devt-827770e-dirty)<br />\R - expands to radio info like: wifi<br />\H - expands to: '$' for help<br /><br />The default value is: Grbl \V [FluidNC \B (\R) \H] for **Grbl 3.4 [FluidNC v3.4.8 (wifi) '$' for help]**<br />$Start/Message=Grbl 1.1g [\H] would give **Grbl 1.1g ['$' for help]** |
| $FakeLaserMode            | $32      | This command is used for Grbl laser compatibility, so senders can set this value. FluidNC is always in laser mode if a laser is configured and the active spindle |
| $Startup/Show             | $SS      | This command allows you to see the startup messages at any time. If you did not have a serial port connected at boot time, this is an alternate way to see those messages. Works from WebUI or any interface. |
| $Settings/Restore         | $RST     | This restores things to defaults values. <br />$RST=$ will restore settings<br />$RST=# Will restore the system offsets G54, etc<br />$RST=* Restores everything above. |
| $GCode/StartupLines       | $N       |                                                              |
| $Build/Info               | $I       |                                                              |
| $System/Sleep             | $SLP     |                                                              |
| $Home                     | $H       | Homes all axes as set up in your config file. You can supply a parameter of axis letters or cycle numbers. $H=XY will home X and Y at the same time. $H=12 will run [cycle](https://github.com/bdring/FluidNC/wiki/FluidNC-Motor-Setup#cycle) 1 then cycle 2 |
| $Home/X                   | $HX      | Home a single axis. This works for all XYZABC axes. This may be disabled via the allow_single_axis config value. |
| <a name="macros_run"> $Macros/Run | $RM | Send $Macros/Run=<num 0 to 3> to run the [macro defined in your config file](https://github.com/bdring/FluidNC/wiki/Macros) | 
| <a name="motors_init"> $Motors/Init | $MI | This is used to reinitialize motors. It is primarily for SPI and UART types. If you forget to have power on at startup or change a setting like run current. You can send $MI to reinitialize the motors. | 
| $Motor/Disable            | $MD      | Manually disables motors. This allows you to manually move them. You can also disable a single axis like $MD=X |
| $GCode/Offsets            | $#       | This show all the offsets G54-G59 G28, G30, G92 and the last probe |
| $Settings/Stats           | $V       |                                                              |
| $Settings/Erase           | $NVX     |                                                              |
| $Alarm/Disable            | $X       | Tries to clear the alarm state.                              |
| $GCode/Check              | $C       |                                                              |
| $GCode/Modes              | $G       |                                                              |
| $Errors/List              | $E       | This lists the description of the error numbers. You can see specific number like $E=5 |
| $Alarms/List              | $A       | This lists the description of the alarm numbers. You can see specific number like $A=5 |
| $Commands/List            | $CMD     | This shows all the commands in this table                    |
| $Settings/ListChanged     | $SC      |                                                              |
| $Settings/List or $S      | $S       | Shows the value of all settings                              |
| $Limits/Show or $Limits   | $Limits  | Enters a mode where the state of the limit switch inputs are shown. This can be used to test the connections. Send **!** to exit this mode. |
| $GrblNames/List or $L     | $L       | Shows the list of ESPxxx commands and the text equivalents.  |
| $GrblSettings/List or $$  | $$       |                                                              |
| $Jog                      | $J       | Used for the special [Grbl Jog mode](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Jogging). |
| $State or $T              | $T       | Shows the current state (Idle, Run, Jog, etc)                |
| $Help or $                | $        | List some basic commands. This is for Grbl compatibility.    |
| $Config/Dump              | $CD      | Displays or saves the current [config](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#live-changes-tuning). |
| $Xmodem/Send              | $XS      | [Send a file to FluidNC via XModem](https://github.com/bdring/FluidNC/wiki/XModem-file-upload) |
| $Xmodem/Receive           | $XR      | [Receive a file from FluidNC via XModem](https://github.com/bdring/FluidNC/wiki/XModem-file-upload) |
| $Channel/Info             | $CI      | Lists all communications channel primarily for developer use. |
| $WebUI/Help               | $ESP     | Gives detail information about WebUI commands.               |
| $WebUI/Help               | $ESP0    |                                                              |
| $WebUI/List               | $ESP400  |                                                              |
| $WebUI/Set                | $ESP401  |                                                              |
| $Radio/State              |          | Gets or sets the on/off state of the radio. $Radio/State=On or Off. |
| $SD/Status or $ESP200     | $ESP200  | [Shows the status of the SD card](https://github.com/bdring/FluidNC/wiki/SD-Card) |
| $SD/List                  | $ESP210  | [Lists the contents of the SD card](https://github.com/bdring/FluidNC/wiki/SD-Card) |
| $SD/Delete                | $ESP210  | Deletes files from the [SD card](https://github.com/bdring/FluidNC/wiki/SD-Card) |
| $SD/Run                   | $ESP220  | Runs a gcode file from the [SD Card](https://github.com/bdring/FluidNC/wiki/SD-Card) |
| $SD/Show or $ESP221 =path | $ESP221  | Displays the contents of an [SD card file](https://github.com/bdring/FluidNC/wiki/SD-Card) |
| $LocalFS/Delete           |          |                                                              |
| $LocalFS/ListJSON =path   |          |                                                              |
| $LocalFS/List             |          | Use this to list the files on the localfs                    |
| $LocalFS/Run              | $ESP700  | To run a gcode file from the localfs send $LocalFS/Run=\<filename\> |
| $LocalFS/Show             | $ESP701  | To display a text file send $LocalFS/Show=\<filename\>       |
| $LocalFS/Format           | $ESP710  | This reformates the LocalFS. You must add =FORMAT after the command as a verification that you really want to do it. $LocalFS/Format=FORMAT |
| $LocalFS/Size             | $ESP720  |                                                              |
| $Bye                      |          | Reboots the processor                                        |
| $System/Control           | $ESP444  | Send $System/Control=RESTART to reboot the processor         |
| $System/Stats             | $ESP420  |                                                              |
| $Firmware/Info            | $ESP800  |                                                              |
| $Notification/Send        | $ESP600  |                                                              |
| $Notification/Setup       |          |                                                              |
| $Sta/Setup                | $ESP103  |                                                              |
| $System/IP                | $ESP111  |                                                              |
| $WiFi/ListAPs             | $ESP410  | This will show all the Wifi access points the ESP32 can see along with the strengths of the signals |
|                           |          |                                                              |



### Settings

Settings are used to set saved values. Most settings are now in the config file, but there a a few like **$Confg/Filename** that need to be outside the config file. You can see all of them with $S. We only support a few standard Grbl $<number> settings. We tried to support any setting that might be used during normal operation like $10. Standard Grbl settings that are used to setup a machine are not supported. This is because FluidNC has many times more settings than Grbl.

You set the value by setting a value like this **$Config/Filename=test.yaml**. You can see the current value by just sending the setting name like **$Config/Filename**. If you send just a part of the setting name like **$STA**, all setting with STA in the name will be show with their current values.

Settings have different types like integer, float, String and Enum. Enum is one of a list of values. You can see the valid type by sending something like **$Wifi/Mode=***. It will respond with **[MSG:INFO: Valid options: Off AP STA STA>AP]**.

The list of settings depends whether your firmware was compiled for WiFi or Bluetooth. Below is a list of all settings.