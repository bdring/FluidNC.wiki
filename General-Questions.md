

## FluidNC Questions

- Read the Wiki. You can search the Wiki using the search box at the top of the GitHub page. If you [start with this link](https://github.com/bdring/fluidnc/search?q=SearchWiki&type=Wikis), it will filter to search only on the Wiki.
- [FAQ](https://github.com/bdring/FluidNC/wiki/FluidNC-FAQ). There are a list of the most frequently asked questions here.
- [Discord](https://discord.gg/MDsRDeNsTE). We have a Discord server where you can often get live help. Be sure to read the rules and etiquette channel first.

## Config File Questions

- [Config File Spec](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview) 
- The table of contents for the Wiki has a hierarchical list of the config file sections.
- There are a lot of [good examples here](https://github.com/bdring/FluidNC/tree/main/example_configs). Many [6 Pack examples](https://github.com/bdring/6-Pack_CNC_Controller/tree/main/FluidNC_configs) are here.

## Hardware Questions

- If you have questions related to hardware (controller, stepper drivers, etc), please contact the seller first. It is frustrating for us to be the support provider for other people's products. Try Internet searches for answers to your problems.
- We have several Wiki pages dedicated to general hardware information
  - [ESP32 I/O Reference](https://github.com/bdring/FluidNC/wiki/ESP32-Pin-Reference)
  - [Controller Design Guidelines](https://github.com/bdring/FluidNC/wiki/Controller-Design-Best-Practices) If you have issues with hardware you designed yourself. Have pictures and schematics ready to show. 
  - [Help with Switches](https://github.com/bdring/FluidNC/wiki/Help-with-Switch-Problems)
- [List of all known Controllers](https://github.com/bdring/FluidNC/wiki/Hardware-that-Runs-FluidNC). This contains documentation links.

## Firmware Crashing Questions

- Send us the [crash report](https://github.com/bdring/FluidNC/wiki/Using-Serial-Port-Monitors#crash-messages-backtrace).
- If the firmware [appears to crash](https://github.com/bdring/FluidNC/wiki/Troubleshooting-Config-File-Problems#reboots) on startup and restarts with a default config, check the messages before the crash. It is very likely the config file had major errors and the firmware intentionally restarted with a default file. Use the error text to figure out what is wrong with your config file.

## Compiling the Firmware 

Most people should not have to compile the firmware. Please use the release files with the automatic installer is possible. We have [some info on compiling here](https://github.com/bdring/FluidNC/wiki/FluidNC-Compiling#use-vs-code--platformio-to-compile).