# FluidNC Wifi and Bluetooth Setup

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
    ip_address: 10.0.0.1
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

