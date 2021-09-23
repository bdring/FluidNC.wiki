# FluidNC Wifi and Bluetooth Setup

**Note:** This is likely to be changed. See the end of this doc.

### Status 

This document is incomplete and evolving daily.

### Wifi and/or Bluetooth

The availability of WiFi and/or Bluetooth is a compile time option. The default is WiFi only. [See this page](https://github.com/bdring/Grbl_Esp32/wiki/FluidNC-Compiling) for more details.

### WiFi Settings

This is done via the config file. The password must be done separately. We don't want that in the config file. There are basic 2 modes for WiFi. 

The first is wifi_ap (Access Point) mode. This creates a new Wifi access point. That you can join. This is the default mode. This is helpful to set up the controller before it knows anything about your personal WiFi router. The default password for this is **12345678**


The second mode is wifi_sta (Station) mode. It is optional to configure this. In this mode the ESP32 will try to connect to your WiFi router. If it fails to do this, it will fall back to AP mode. This allows you to correct any errors that may be preventing STA mode.

### comms:

```yaml
comms:
  telnet_enable: true
  telnet_port: 23
  http_enable: true
  http_port: 80
  hostname: fluidnc
  wifi_ap:
    ssid: FluidNC
    ip_address: 192.168.0.1
    gateway: 10.0.0.1
    netmask: 255.255.0.0
    dhcp: true
    channel: 1

  wifi_sta:
    ssid: yourSSID
    ip_address: 10.0.0.1
    gateway: 10.0.0.1
    netmask: 255.255.0.0
    dhcp: true

```

### paswords

The passwords are stored in flash memory and not in a config file. There are no commands to tell you the current password. This offers a little bit of security. Someone with direct access to the ESP32 can dump the flash and find the password. For better security you should use a network firewall. 

- **Station (your home wifi) Password** $Sta/Password=<password>

**Note:** Your console does not know you are sending a password, so it will be displayed as you type it.

### wifi_sta DHCP address

In this mode your router will assign an address. You will be able to see it in the boot messages. In the case below it is 192.168.1.19. You would use this as the address in your web browser.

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

This is an example of failing to connect in wifi_sta mode and switching to wifi_ap mode.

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

Check the signal strength of the target wifi with **$Wifi/ListAPs**

```
{"AP_LIST":[{"SSID":"Barts-WLAN","SIGNAL":"82","IS_PROTECTED":"1"},{"SSID":"4ag2hc1lj2ek7","SIGNAL":"32","IS_PROTECTED":"1"},{"SSID":"TheWIFI-2","SIGNAL":"30","IS_PROTECTED":"1"}]}
```

## New proposed way

Having network settings in the config file is frustrating. You need a good network connection in order to edit and upload your config file. 

This method removes the **comms:** group from the config file. It is replaced by $ Settings. This is similar to Grbl_ESP32 except...

- $Radio/mode is gone
- $Wifi/Enable and $Bluetooth/Enable are new
- $WiFi/Mode is new with options (STA, AP, STA_AP) AP=AP only STA_AP tries STA then falls back to AP

STA refers to "Station" which would be your local wifi. Send **$STA** to see all the current values.

- **$Sta/SSID** This is the SSID (service set identifier) of you local WiFi router.
- **$Sta/Password** This is the password for you local WiFi router. 
- **$Sta/IPMode** (DHCP or Static) Typically your router will give you an address to use at the time of connection. Use **DHCP** for that mode. If you have set up your router to use a specific address, use the **Static** mode.
- **$Sta/IP** Set this to an IP address if you are using **Static** mode, otherwise the value is ignored.
- **$Sta/Gateway**
- **$Sta/Netmask**

AP refers to "Access Point". This is a WiFi access point on the ESP32. Send **$AP** to see all the current values.

- **$AP/SSID** This is the SSID name for the access point. The default is "FluidNC"
- **$AP/Password** The password will not be show when you request the current value. The default password is 123456768
- **$AP/IP**
- **$AP/Channel**

Other settings

- **$System/Hostname**
- **$Http/Enable**
- **$Http/Port**
- **$Telnet/Enable**
- **$Telnet/Port**
- **$WiFi/Enable** This is used to turn WiFi on or off
- **$WiFi/Mode** (AP, STA or STA_AP) This is the mode the wifi will use. STA_AP means it will attept to use STA, then fall back to AP mode

- $Notification/Type
- $Notification/T1
- $Notification/T2   
- $Notification/TS  

 