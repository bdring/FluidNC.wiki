# FluidNC Wifi and Bluetooth Setup

### Status 

This document is incomplete and evolving daily. Suggestions are encouraged.

### Wifi and/or Bluetooth

The ESP32 cannot do wifi and Bluetooth at the same time because there is only one radio. Both take use a lot of code space, so we have 2 versions of the pre-compiled firmware (wifi & bt). Install the one you plan to use. You can still choose the noradio and wifibt options if you compile yourself. [See this page](https://github.com/bdring/Grbl_Esp32/wiki/FluidNC-Compiling) for more details.

### WiFi Settings

All of the radio options are set by $ settings and not via the config file. This was done to help make sure you have a stable radio setup while developing and fine tuning your config file. The list of setting available depends on what compiled version you are using. You will not see the Bluetooth options while using the WiFi firmware.

Below are all the settings.

**STA** refers to "Station" which would be your local wifi. Send **$STA** to see all the current values.

- **$Sta/SSID** This is the SSID (service set identifier) of you local WiFi router.
- **$Sta/Password** This is the password for you local WiFi router. 
- **$Sta/IPMode** (DHCP or Static) Typically your router will give you an address to use at the time of connection. Use **DHCP** for that mode. If you have set up your router to use a specific address, use the **Static** mode.
- **$Sta/IP** Set this to an IP address if you are using **Static** mode, otherwise the value is ignored.
- **$Sta/Gateway**
- **$Sta/Netmask**

**AP** refers to "Access Point". This is a WiFi access point on the ESP32. Send **$AP** to see all the current values.

- **$AP/SSID** This is the SSID name for the access point. The default is "FluidNC"
- **$AP/Password** The password will not be show when you request the current value. The default password is 12345678
- **$AP/IP**
- **$AP/Channel**

Other settings

- **$System/Hostname**
- **$Http/Enable**
- **$Http/Port**
- **$Telnet/Enable**
- **$Telnet/Port**
- **$WiFi/Mode** (AP, Off, STA or STA>AP) This is the mode the wifi will use. STA>AP means it will attempt to use STA, then fall back to AP mode

- $Notification/Type
- $Notification/T1
- $Notification/T2   
- $Notification/TS  

### passwords

There are no commands to tell you the current password. This offers a little bit of security. Someone with direct access to the ESP32 can dump the flash and find the password. For better security you should use a network firewall. 

**Note:** Your console does not know you are sending a password, so it will be displayed as you type it.

### WiFi STA DHCP address

In this mode your router will assign an address. You will be able to see it in the startup messages. In the case below it is 192.168.1.19. You would use this as the address in your web browser.

```
[MSG:INFO: STA SSID Barts-WLAN DHCP]
[MSG:INFO: Connecting.]
[MSG:INFO: Connecting..]
[MSG:INFO: Connecting...]
[MSG:INFO: Connected - IP is 192.168.1.19]
[MSG:INFO: WiFi on]
[MSG:INFO: Start mDNS with hostname:http://fluidnc.local/]
[MSG:INFO: SSDP Started]
[MSG:INFO: HTTP Started]
[MSG:INFO: Telnet Started on port 23]


```

### Troubleshooting

This is an example of failing to connect in STA mode and switching to AP mode.

```
[MSG:INFO: STA SSID Barts-WLAN DHCP]
[MSG:INFO: Connecting.]
[MSG:INFO: Connecting..]
[MSG:INFO: Connecting...]
[MSG:INFO: Connecting....]
[MSG:INFO: Connecting.]
[MSG:INFO: Connecting..]
[MSG:INFO: Connecting...]
[MSG:INFO: Connecting....]
[MSG:INFO: Connecting.]
[MSG:INFO: Connecting..]
[MSG:INFO: AP SSID FluidNC IP 10.0.0.1 mask 255.255.255.0 channel 1]
[MSG:INFO: AP started]
[MSG:INFO: WiFi on]
[MSG:INFO: Captive Portal Started]
[MSG:INFO: HTTP Started]
[MSG:INFO: Telnet Started on port 23]
```

### Signal Strength

Check the signal strength of the target wifi with **$Wifi/ListAPs**. It is in JSON format because it is primarily used by the WebUI and senders.

```
{"AP_LIST":[{"SSID":"Barts-WLAN","SIGNAL":"82","IS_PROTECTED":"1"},{"SSID":"4ag2hc1lj2ek7","SIGNAL":"32","IS_PROTECTED":"1"},{"SSID":"TheWIFI-2","SIGNAL":"30","IS_PROTECTED":"1"}]}
```

### Special Characters

SSIDs and password often use special characters. [See this FAQ note on character limitations](https://github.com/bdring/FluidNC/wiki/FluidNC-FAQ#special-character-issue).


 