# FluidNC Compiling

## Using pre-compiled files.

The intent of this project is to remove the need to compile for most users. The compiled versions are on the [releases page](https://github.com/bdring/FluidNC/releases). 

 - Go to the [FluidNC project page](https://github.com/bdring/FluidNC) on Github
 - Click on the [releases link](https://github.com/bdring/FluidNC/releases) on the right side of the page.
 - Click on the release that you want.
 - Download the zip file for your operating system from the **Assets** section of the release. **Do not** download the source code to use pre-compiled files.
 - Unzip it in a folder on your computer. Do not try to run from inside the zip file. Make sure it is fully extracted before you start. On some operating systems, like Windows, the folder should be on native drives, not a networked folder.
 - Connect the ESP32 via USB. It is best to remove all other USB/Serial devices while installing it because it might try each one.
 - Run either **install-wifi.bat** or **install-bt.bat** (.sh on other OS's). Make sure you are running the script while in that that folder.
 - If you are doing a first time install, run **install-fs.bat** (or .sh) to install the file system, including the WebUI. If you already have a config file or other files on an ESP32, they will be deleted, so this is not recommended for upgrading firmware.
 - You may notice a message like this `E (38) SPIFFS: mount failed, -10025` on the first run of the firmware. This is normal. It only happens on the first boot and is formatting the flash file system. It could take a long time on ESP32s with larger flash memories.
 - You now need to load a config file. The instructions on how to do this [are here](https://github.com/bdring/FluidNC/wiki/FluidNC-Compiling#configuring).

**Troubleshooting**

 - If you get a message like `Connecting .....___.....____.....` and eventually times out [see this FAQ entry](https://github.com/bdring/FluidNC/wiki/FluidNC-FAQ#when-loading-firmware-i-get-a-message-like-connecting-_-and-it-eventually-times-out).
 - Some people have solved issues by lowering the upload speed. Try editing the file install-wifi.bat (or -bt) and changing**--baud 921600** to **--baud 115200**, then running script.
 - Windows 11. There are some unconfirmed reports that some USB/Serial drivers are not working correctly with the DTR and RTS pins used to start the bootloader. If you have some communication with the ESP32, but it will not load the firmware, try using a PC with another OS. You could also research the driver for the USB chip. The chip is typically a CP2102 (Silicon Labs) or CH340 (Jiangsu Qin Heng). The CH340 might be the one with issues. 

## Fluidterm

Fluidterm is a serial console that automatically loads are uploading firmware. This will show you the boot messages and allow you to interact with FluidNC. To close it you can send CTRL+] or close the window.

## Upgrading Firmware.

- Run the first few steps above, but **do not** install the file system.
- If the release notes say that the WebUI has been updated, you need to upload **index.html.gz** from the wifi folder. Do this using the local file [system upload feature in the WebUI](https://github.com/bdring/FluidNC/wiki/Local-File-System#webui-use).

## Over the air (OTA) Updates

If you use the method above to upgrade, it will overwrite your config file. Be sure you have a copy of that file on your PC before upgrading.

If you have Wifi and the WebUI running, you can update via the FluidNC tab. This will not overwrite your config file. Click the yellow cloud icon to upload your compiled binary (.bin) file. The compiled binaries are in the **bt** or **wifi** folders of downloaded releases.

<img src="https://github.com/bdring/FluidNC/wiki/images/ota_icon.png" width="400">

If the upgrade affects the WebUI, you will need to upload **index.html.gz** from the [FluidNC/data](https://github.com/bdring/FluidNC/tree/main/FluidNC/data) folder of the repo by clicking on the green folder icon in the image above. 

## Use VS Code & PlatformIO to Compile

VS Code $ PlatformIO is the only method we offer support for compiling. It allows us to control a lot more things than something like the Arduino IDE. We need to control libraries and the versions. Advanced users can use other methods, but please don't expect detailed help with that.

## Compile time options

FluidNC supports both WiFi and Bluetooth connectivity. These libraries have a big impact on firmware size. By default only WiFi is enabled. You can use either one, both or none by changing the platformio.ini file.

Please use git to acquire the firmware source files. This will insure the version displayed is accurate and there is way for us to see any changes you may have made. **If you do not use Git, we cannot support you.**

There is a line near the top **deafault_envs = wifi** Change it per below.

- For Bluetooth only **default_configs = bt**
- For WiFi and Bluetooth **default_configs = wifibt**
- For neither **default_envs = noradio**

## Configuring

You need to create and upload a [config file](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview) to tailor the firmware to your machine. If you do not do this, you will see this message **[MSG:WARN: Cannot open config file:config.yaml]**. That says it cannot find the default file called config.yaml. If you have a working machine definition from Grbl_ESP32, you can use an automated method. [See this FAQ entry](https://github.com/bdring/FluidNC/wiki/FluidNC-FAQ#is-there-an-easy-way-convert-from-grbl_esp32).

In this mode you can play with a virtual 3 axis machine. You can jog it and try a few things. You cannot do anything that requires feedback from a real machine like homing, probing or reading from an SD card.

The easiest way to upload a config file is via **FluidTerm**. 
- Use the **CTRL+U** key to start the process
- Select the file you want to upload
- Confirm the the filename you want to store it as (default is the same name)
- After the upload is done, you need to tell FluidNC to use it with **$Config/Filename=<yourfile.yaml>**

You can also upload a file via the WebUI. Be sure to send **$Config/Filename=<yourfile.yaml>** at the console and restart FluidNC.

<img src="https://github.com/bdring/FluidNC/wiki/images/WebUI_upload.png" width="400">

You can see all files that have been uploaded to the local file system with the **$LocalFS/List** command. This is a good way to check to see if the files have been uploaded.

## Versioning

When you compile yourself the versioning is meaningless because we do not know if any changes were made. The version string will look something like this 
```
[FluidNC v3.1.4 (Devt-a39e92c-dirty) (wifi) '$' for help]
```
Whatever `v3.x.x` is does not mean anything significant. `(Devt-a39e92c-dirty)` indicates the git branch and last commit you pulled the source code from. dirty means there has been a change. 

## Submitting Changes

What have [pull request guidelines](https://github.com/bdring/FluidNC/wiki/Pull-Request-Guidelines) that must be followed.

## Backtrace Decoding (Windows)

If you get a crash you typically get a **backtrace** report printed on the serial port before it reboots with a default config. This lists the memory address where the crash occurred and all the calling functions on the stack. It looks like this.

```
Backtrace:0x400EE971:0x3FFB2540 0x400E40D1:0x3FFB26C0 0x40081B4A:0x3FFB26F0 0x400FCC78:0x3FFB2710 0x400E05F2:0x3FFB2730 0x401A823B:0x3FFB2750 0x400DAA6B:0x3FFB2770 0x400DA48A:0x3FFB2790 0x400DA6CE:0x3FFB27B0 0x400DDAE7:0x3FFB27E0 0x4010BF1E:0x3FFB2820
```

In the FluidNC release package, we include files called **wifi-firmware.elf** (Executable and Linkable Format) and **bt-firmware.elf** that can decode the addresses to functions, files and line numbers.

You need a program called **addr2line** to do the decoding. This is installed with platformio and is the best way to get it.

addr2line is located in...

``` 
..\Users\<user>\.platformio\packages\toolchain-gccmingw32/bin/
```

In the folder that contains the elf file, send this command line with \<user\> replaced with your username and \<addresses\> replaced with the backtrace addresses

```
C:\Users\<user>\.platformio\packages\toolchain-gccmingw32/bin/addr2line.exe -a <addresses> -e wifi-firmware.elf
```

In my case the command line would look like this.

```
C:\Users\barto\Downloads\fluidnc-v3.4.6-win64> C:\Users\barto\.platformio\packages\toolchain-gccmingw32/bin/addr2line.exe -a 0x400EE979:0x3FFB2540 0x400E40D1:0x3FFB26C0 0x40081B4A:0x3FFB26F0 0x400FCC80:0x3FFB2710 0x400E05F2:0x3FFB2730 0x401A8243:0x3FFB2750 0x400DAA6B:0x3FFB2770 0x400DA48A:0x3FFB2790 0x400DA6CE:0x3FFB27B0 0x400DDAE7:0x3FFB27E0 0x4010BF26:0x3FFB2820 -e wifi-firmware.elf
```