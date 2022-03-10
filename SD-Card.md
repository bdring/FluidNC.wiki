![SD Card](http://www.buildlog.net/blog/wp-content/uploads/2018/08/pny_micro_sd_card-150x150.jpeg)

## Overview
By default an SD card is not configured. If you want an SD card you need to set up **sdcard** and [**spi**](https://en.wikipedia.org/wiki/Serial_Peripheral_Interface) in your [config.yaml](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview) . If you successfully setup both you will see messages like this:

```
[MSG:INFO: SPI SCK:gpio.18 MOSI:gpio.23 MISO:gpio.19]
[MSG:INFO: SD Card cs:gpio.5 dectect:I2SO.27]
```

## Config File

### spi Section

Here is the config file section for **spi**:

```yaml
spi:
  miso_pin: gpio.19
  mosi_pin: gpio.23
  sck_pin: gpio.18
```

- **miso_pin** must be a native pin to the microcontroller and have input capability
- **mosi_pin** must be a native pin to the microcontroller and have output capability
- **sck_pin** must be a native pin to the microcontroller and have output capability

It is recommended that you use the [default pin numbers](https://github.com/bdring/FluidNC/wiki/ESP32-Pin-Reference#default-pin), because these have been thoroughly tested, but other pins should work.

### sdcard Section

You need an **sdcard** section with at least the **cs_pin** defined. The **card_detect_pin** is supported, but there are no features associated with it other than showing it in the startup messages.

Here is the config file section for **sdcard**:

```yaml
sdcard:
  cs_pin: gpio.5
  card_detect_pin: NO_PIN
```

- **cs_pin** Chip select pin. Capabilities native, output
- **card_detect_pin** Capabilities input


## Control Commands

It is recommended you use the commands that start with **$SD/**. The numeric versions like [ESP210] are still supported and used by some senders, but they may be removed some day and the **$SD/** type are easier to remember and support. Send `$CMD` to list all commands and also show the numeric versions of each command.

Note: If you have [authentication](https://github.com/bdring/Grbl_Esp32/wiki/Settings#authentication) enabled (which is not the default), you will need to supply a password for some of the commands. Send `$SD/List pwd=admin` (this assumes you are using the default password of "admin") to list files authenticated with the password "admin".

### $SD/Status - Get SD Card Status

Sending `$SD/Status` will return the current status of the SD card. 

### $SD/List - Get SD Card Content

Sending `$SD/List` will list all the files. This is recursive and will search all subdirectories. Each file will print like this:

  [FILE:/FOO.NC|SIZE:29547]

**/FOO.NC** is the filename including the directory (in this case the directory is the root). Files in the root directory are shown with a slash in front. Technically this is the proper name for the file, but you don't need to use it with the commands if the file is located in the root directory.

The number following **SIZE:** is the file size. 

### $SD/Run - Run File From SD Card

Sending `$SD/Run=/Foo.nc` will run file **/Foo.nc**

**Notes:**

- If in alarm mode, this command will fail with error 9
- To **Pause/Restart** Just use the normal grbl cycle start and feedhold commands
<!-- todo: what are the "normal grbl cycle start and feedhold commands" or where do I find them? -->
- To **Stop/Quit a file** Use Grbl Reset. The best way to do this is to do a feed hold then a Grbl Reset. The last line will be reported. Keep in mind that the feedhold will have stopped a move in progress and there will be more moves in the buffer. Restarting and reseting all the modal things is very tricky and left to the sender.
<!-- todo: what is the "Grbl Reset" text-to-type? -->
- **Errors** Any gcode errors in the SD card file will terminate the job. The offending line number of the file will be reported.
<!-- todo: an example line here would be great as in Status below. -->
- **Status** When an SD card job is running, the percent of bytes completed  is appended to the status string, shown in the following example as **SD:45.5**:

  <Idle|WPos:195.000,144.000,19.000|Bf:15,128|FS:0.000,0.000|Pn:P|WCO:-195.000,-144.000,-19.000|SD:45.5> 

### $SD/Show=Foo.nc - View a File

Sending `$SD/Show=Foo.nc` will display the contents of file **Foo.nc**

### Adding or Uploading Files to SD Card

From a terminal program such as [fluidterm](https://github.com/bdring/FluidNC/wiki/fluidterm-usage) prefix the local name with **/sd** and it will upload to the SD card. Sending `/sd/Foo.nc` will upload **Foo.nc** to the root directory.

Or you can add files by moving the SD card to a PC, or [via the WebUI](FluidNC-Config-File-Overview#uploading).

### $SD/Delete - Delete a File

Sending `$SD/Delete=/Foo.nc` will delete **/Foo.nc**.



## Card Formatting

The firmware uses the [Arduino SD library](https://www.arduino.cc/en/Reference/SD). In general, the smallest, oldest and slowest cards tend to work best with this library.

Some people have trouble when SD cards have been formatted by Windows, but were able to solve the problem by formatting with [SD Card Formater](https://sd-card-formatter.en.uptodown.com/windows)


## File Names

The maximum length of the filename is 30 characters.

## File Sizes

The limitation is that the card cannot be formatted with exFAT, it must be formatted as FAT-32.  FAT-32 has a limitation of a maximum individual file size of 4GB.  The total size of the file system can be much larger, but  in practice windows will not format a FAT32 partition larger than 32GB.


## Troubleshooting

 - **Getting responses with "No SD Card"** Check your startup messages with `$SS` to see if the card has any configuration errors.
