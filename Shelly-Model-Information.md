# Device Support Matrix
| Device | Supported | Supported Since | Notes |
|--------|:---------:|-----------------|-------|
|[Shelly 1](#shelly-1)|✅|v0.0.1||
|[Shelly 1PM](#shelly-1pm)|✅|v0.0.1||
|[Shelly 2.5](#shelly-25-relay)|✅|v0.0.1||
|[Shelly 4Pro](#shelly-4pro)|✅|v0.0.10|Needs physical validation|
|[Shelly Dimmer/SL](#shelly-dimmersl)|✅|v0.0.1||
|[Shelly Door/Window](#shelly-doorwindow)|✅|v0.0.1||
|[Shelly Door/Window 2](#shelly-doorwindow-2)|✅|v0.2.3||
|[Shelly H&T](#shelly-ht)|✅|v0.0.1||
|[Shelly Flood](#shelly-flood)|✅|v0.0.1||
|[Shelly DS1820 Add-on](#shelly-ds1820-add-on)|✅|v0.0.6||
|[Shelly DHT22 Add-on](#shelly-dht22-add-on)|✅|v0.0.6||
|[Shelly Detached Switch Add-on](#shelly-detached-switch-add-on)|✅|v0.1.0||
|[Shelly Bulb](#shelly-bulb)|✅|v0.0.6|Needs physical validation|
|[Shelly Bulb Vintage](#shelly-bulb-vintage)|✅|v0.0.6||
|[Shelly Bulb Duo](#shelly-bulb-duo)|✅|v0.0.4||
|[Shelly EM](#shelly-em)|✅|v0.0.7||
|[Shelly 3EM](#shelly-3em)|✅|v0.0.7|Needs physical validation|
|[Shelly RGBW2](#shelly-rgbw2)|✅|v0.0.10||
|[Shelly Plug (US)](#shelly-plug-us)|✅|v0.0.6||
|[Shelly PlugS](#shelly-plugs)|✅|v0.0.6||
|[Shelly i3](#shelly-i3)|✅|v0.2.2||
|[Shelly Button1](#shelly-button1)|✅|v0.2.3||
|[Shelly Gas](#shelly-gas)|✅|v0.3.0||
|[Shelly Uni](#shelly-uni)|❌|N/A||
|[Shelly Motion](#shelly-motion)|❌|N/A||

***

# Shelly 1
[Product Page](https://shelly.cloud/shelly1-open-source/)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_1/s1_x1-500x500.jpg)

The Shelly 1 is a simple on/off relay device. There are no special functions besides the capability of the on/off relay.

***

# Shelly 1PM
[Product Page](https://shelly.cloud/shelly-1pm-wifi-smart-relay-home-automation/)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_1pm/shelly1pm_x1-500x500.jpg)

The Shelly 1PM is an upgraded Shelly 1. This is based on the Shelly 1, but adds power reporting, energy consumption, and internal temperature monitoring.

***

# Shelly 2.5 (Relay)
[Product Page](https://shelly.cloud/shelly-25-wifi-smart-relay-roller-shutter-home-automation/)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_25/shelly25_x1_ce_ul-500x500.jpg)

The Shelly 2.5 can be equated to two Shelly 1PM's in a single enclosure. This has two controllable relays with separate power reporting and energy consumption on each "Channel". Shelly MQTT exposes half of this device as a single device in Indigo.

Making a new device will require you to specify which Channel you are using. The internal temperature will be shared between both Indigo devices.

***

# Shelly Dimmer/SL
[Product Page](https://shelly.cloud/wifi-smart-home-automation-shelly-dimmer/)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_dimmer/s_dimmer_x1-500x500.jpg)

The Shelly Dimmer/SL is similar to a Shelly 1PM in that it reports power and energy usage, and internal temperature. However, it allows for dimmable control of the load. 

***

# Shelly Door/Window
[Product Page](https://shelly.cloud/wifi-smart-home-automation-door-window-sensor/)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_door_window/s_door_x1-500x500.jpg)

The Shelly Door/Window is a small device whose main purpose is to determine if something is open or closed. However, the device contains a lux sensor to detect brightness. This is a battery operated device, so data is reported at lower frequencies. The battery level of this device is reported and displayed nicely in the Indigo UI.

***

# Shelly Door/Window 2
[Product Page](https://shelly.cloud/wifi-smart-home-automation-door-window-sensor/)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_door_window/s_door_x1-500x500.jpg)

The Shelly Door/Window 2 is a Shelly Door/Window with upgraded internals for better power management and internal temperature monitoring.

***

# Shelly H&T
[Product Page](https://shelly.cloud/shelly-humidity-and-temperature/)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_ht/s_ht_x1-500x500.jpg)

The Shelly H&T is a battery-operated humidity and temperature sensor. The device configuration allows you to convert temperature to different units as well as provide custom adjustments to both sensor values. This allows you to correct inaccurate sensors. The battery level of this device is reported and displayed nicely in the Indigo UI. This device will go into sleep mode when data does not need to be sent back, so data will be updated at a lower frequency.

***

# Shelly Flood
[Product Page](https://shelly.cloud/shelly-flood-and-temperature-sensor-wifi-smart-home-automation/)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_flood/shelly_flood_x1-500x500.jpg)

The Shelly Flood is a battery-operated water detection device with a temperature sensor. This temperature sensor  value can be configured to display different units and can also be manually adjusted. The battery level of this device is reported and displayed nicely in the Indigo UI. This device will go into sleep mode when data does not need to be sent back, so data will be updated at a lower frequency.

***

# Shelly DS1820 Add-on
[Product Page](https://shopusa.shelly.cloud/temperature-sensor-addon-for-shelly-1-1pm-wifi-smart-home-automation-1#334)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_addon/shelly_addon-500x500.jpg)

The DS1820 add-on is a "hat" that plugs into a Shelly 1 or Shelly 1PM and provides up to 3 temperature tensors.

***

# Shelly DHT22 Add-on
[Product Page]()

The DHT22 add-on is a temperature and humidity add-on sensor for the Shelly 1 or Shelly 1PM.

***

# Shelly Detached Switch Add-on

This is a virtual device created by the plugin that allows you to have an individual device for the switch input of a supported Shelly device. The switch input can be put into a "detached" state where the switch does not control the relay automatically. This mode can be used to gain an input device and this input can be represented as an individual device within Indigo. The "Detached Switch" device can be added to the following devices:

* Shelly 1
* Shelly 1PM
* Shelly 2.5
* Shelly 4 Pro
* Shelly Dimmer/SL

***

# Shelly Bulb
[Product Page](https://shopusa.shelly.cloud/shelly-bulb-wifi-smart-home-automation-1#180)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_bulb/shelly_bulb_x1_white-500x500.jpg)

The Shelly Bulb is an RGBW light bulb with a Shelly controller integrated into it. There is no power or energy monitoring at the moment.

***

# Shelly Bulb Vintage
[Product Page](https://shopusa.shelly.cloud/shelly-vintage-a19-wifi-smart-home-automation#328)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_vintage/shelly_vintage_A60-500x500.jpg)

The Shelly Vintage is a classic-style lightbulb that has dimming capabilities. This device supports power and energy monitoring.

***

# Shelly Bulb Duo
[Product Page](https://shopusa.shelly.cloud/shelly-duo-wifi-smart-home-automation-1#326)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_duo/shelly_duo_x1-500x500.jpg)

The Shelly Duo is a smaller lightbulb with dimming control and temperature control.

# Shelly EM
[Product Page](https://shopusa.shelly.cloud/shelly-em-50a-clamp-wifi-smart-home-automation#202)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_em/shelly_em_1x_50a-500x500.jpg)

The Shelly EM is a device designed for energy monitoring. It has two current monitoring clamps and can measure energy, energy returned, power, reactive power, and voltage. 

***

# Shelly 3EM
[Product Page](https://shop.shelly.cloud/shelly-3em-wifi-smart-home-automation)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_3em/shelly_3em-500x500.jpg)

The Shelly 3EM is very similar to the Shelly EM except that it has the capability of monitoring 3-phase power and the power factor.

***

# Shelly 4Pro
[Product Page](https://shop.shelly.cloud/shelly-4pro-wifi-smart-home-automation#67)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_4pro/shelly_4pro_x1-500x500.jpg)

The Shelly 4Pro is a din-mountable device that can control 4 high-power relays. This is basically 4 Shelly 1PM's in a single device. It has energy and power monitoring on each channel and each channel has separated inputs and outputs.

***

# Shelly RGBW2
[Product Page](https://shopusa.shelly.cloud/shelly-rgbw2-wifi-smart-home-automation-1#220)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_rgbw2/s_rgbw2_x1-500x500.jpg)

The Shelly RGBW2 is a small device the can power a 12 or 24 volt LED strip. This has power monitoring, but not energy monitoring.

***

# Shelly Plug (US)
[Product Page](https://shop.shelly.cloud/shelly-plug-wifi-smart-home-automation#71)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_plug/shelly_plug_x1_white-500x500.jpg)
![](https://shopusa.shelly.cloud/image/cache/catalog/shelly_plug_us/shelly_plug_us_x1-500x500.jpg)

Plug-and-play device that can control and measure the power of a device.

***

# Shelly PlugS
[Product Page](https://shop.shelly.cloud/shelly-plug-s-wifi-smart-home-automation#62)

![](https://shop-cdn-1.shelly.cloud/image/cache/catalog/shelly_plugs/s_plug_s_x1-500x500.jpg)

Plug-and-play device that can control and measure the power of a device.

***

# Shelly i3
[Product Page](https://shop.shelly.cloud/shelly-i3-wifi-smart-home-automation#363)

![](https://shop.shelly.cloud/image/cache/catalog/shelly_i3/shelly_i3_x1-500x500.jpg)

3-input device.

***

# Shelly Button1
[Product Page](https://shop.shelly.cloud/shelly-button1-wifi-smart-home-automation-2#438)

![](https://shop.shelly.cloud/image/cache/catalog/shelly_button1/shelly_button1_white_x1-500x500.jpg)

WiFi-operated action and scenes activation button.

***

# Shelly Gas
[Product Page](https://shop.shelly.cloud/shelly-gas-cng-wifi-smart-home-automation#343)

![](https://shop.shelly.cloud/image/cache/catalog/shelly_gas/shelly_gas_eu-500x500.jpg)

WiFi-operated gas sensor with sound and light alarm. Variants include EU/US versions with Compressed Natural Gas (CNG) and Liquefied Petroleum Gas (LPG) detection.

***

# Shelly Uni
[Product Page](https://shop.shelly.cloud/shelly-uni-wifi-smart-home-automation#394)

![](https://shop.shelly.cloud/image/cache/catalog/shelly_uni/shelly_uni_x1-500x500.jpg)

Shelly UNI is the smallest universal module that can make any old appliance smart! With this tiny, insulated chip, you can control any sensor and measure it, such as a liquid level sensor to measure the level of, or even automate the auto-filling system. No more waiting around in the morning for your coffee machine to heat its water and prepare your coffee! Just connect it to Shelly UNI and switch it on remotely as you please, or on a set schedule.

***

# Shelly Motion
[Product Page](https://shop.shelly.cloud/shelly-motion-wifi-smart-home-automation)

![](https://shop.shelly.cloud/image/cache/catalog/shelly_motion/shelly_motion-500x500.jpg)

Always connected Wi-Fi Motion Sensor with over 1 year battery life, powered by Silicon Labs Wi-Fi IoT Solutions. Featuring a 6500 mAh rechargeable battery.