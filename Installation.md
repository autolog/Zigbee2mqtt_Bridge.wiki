## Prerequisites and Installation

These are the elements  the structure of how the Indigo  Zigbee2mqtt Bridge Plugin works with Zigbee2mqtt. There are six elements required:

1. [MQTT Broker](#mqtt-broker)
2. [Zigbee Dongle](#zigbee-dongle)
3. [Zigbee2mqtt](#zigbee2mqtt)
4. [Zigbee2mqtt Bridge Plugin](#zigbee2mqtt-bridge-plugin)
5. [Zigbee Devices](#zigbee-devices)
6. [MQTT Explorer](#mqtt-explorer)

---

### MQTT Broker

An MQTT broker is required by the plugin and Zigbee2mqtt (implied by its name !).

There are numerous MQTT Brokers available but two common ones in use by Indigo users are Mosquitto and the MQTT Broker plugin by Joe (aka @FlyingDiver) on the Indigo forums. 

Information about the Mosquitto Broker is here: [Eclipse Mosquitto™](https://mosquitto.org)

Information about the Indigo MQTT Broker plugin is here: [MQTT Broker](https://www.indigodomo.com/pluginstore/260/)

---

### Zigbee Dongle

A dongle is required so that Zigbee2mqtt can  communicate with Zigbee devices.

There are some recommended dongles (aka adapters) on the Zigbee2mqtt website [here](https://www.zigbee2mqtt.io/guide/adapters/).

Users involved in the plugin beta testing have tended to use the following which have the advantage of being Pre-flashed with Z-Stack 3.x.0 coordinator firmware which is required for Zigbee2mqtt.

- [SONOFF Universal Zigbee 3.0 USB Dongle Plus](https://www.amazon.co.uk/SONOFF-Universal-Gateway-Antenna-Assistant/dp/B09KXTCMSC) UK
- [SONOFF Universal Zigbee 3.0 USB Dongle Plus](https://www.amazon.com/SONOFF-Gateway-Universal-Assistant-Wireless/dp/B09KXTCMSC) USA
- [2 x SONOFF Universal Zigbee 3.0 USB Dongle Plus](https://www.amazon.com/SONOFF-Gateway-Universal-Assistant-Wireless/dp/B0BFHBPW4C) USA

The firmware on the dongles can be kept up-to-date by flashing an update. With the above dongles, it can be comparatively easily done via a Python script that will run on a Mac. Details of how to do this (with disclaimer) are here: TODO: setup link

---

### Zigbee2mqtt

Zigbee2mqtt allows you to use your Zigbee devices without the Zigbee vendor's bridge or gateway.
It bridges events and allows you to control your Zigbee devices via MQTT. 

Zigbee2mqtt is open source and runs on a lot of different hardware platforms.

Full details of the Zigbee2mqtt can be found here: [Zigbee2mqtt Information](https://www.zigbee2mqtt.io)

The install of Zigbee2MQTT is outside of the scope of this plugin documentation. However, users involved in the plugin beta testing of this plugin have successfully run Zigbee2mqtt on a Raspberry Pi and in a Python VENV (virtual Environment) on an Apple Mac (both Intel and Apple Silicon). See [Zigbee2mqtt Installation](https://www.zigbee2mqtt.io/guide/installation/).

There are knowledgeable users who can offer you support via the Indigo forums: [Zigbee2mqtt Installation Help](https://forums.indigodomo.com/viewtopic.php?f=386&t=26967)

Once Zigbee2mqtt is installed it needs to be configured to work with MQTT and the plugin.

It is recommended to use the Zigbee2mqtt Frontend (web UI). Details about this are here: [Frontend](https://www.zigbee2mqtt.io/guide/configuration/frontend.html)

The zigbee2mqtt **configuration.yaml** file has to be edited and the option **frontend: true** has to be set.

Once this is done, it is now easiest to use the Zigbee2mqtt Web UI (normally accessible by going to http://{IP ADDRESS OF DEVICE WHERE ZIGBEE2MQTT INSTALLED}:8080 (that is unless it has been chenged in the configuration file.

**Note**: For a Python Vens install on a Mac, the configuration file is here: _/opt/zigbee2mqtt/data/configuration.yaml_

Navigate to the Settings (main tab) > MQTT (secondary tab):

![img_zigbee2mqtt_settings_mqtt](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee2mqtt_settings_mqtt.png)


Complete the details for the connection to MQTT.

<div align="left"><img src="https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_important.png" alt="Hubitat Plugin for Indigo Logo"></div>

In order for the plugin to work, the **Include device information** (at the bottom of the MQTT tab) needs to be set as it uses this information to discover the properties of the Zigbee devices so that it can determine how to support them.

<div align="left"><img src="https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee2mqtt_settings_mqtt_include_device_info.png" alt="Hubitat Plugin for Indigo Logo"></div>

---

### Zigbee2mqtt Bridge plugin

Download the plugin from the Indigo Plugin Store. Pre-releases may be available on Github.

Install in the normal way by double clicking the downloaded plugin which will install the plugin in Indigo.

You will then be presented with the plugin configuration dialogue:![img_plugin_config](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_plugin_config.png)

Select the logging level, normally *Informational Messages*. If you want to be able to view the messages sent and received from the MQTT broker, you have to select *MQTT Topic Logging Messages*. The devices for which messages are to be logged are selected by editing the device settings of  the Coordinator device (see Coordinator Device in the Devices section).

<div align="left"><img src="https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_important.png" alt="Hubitat Plugin for Indigo Logo"></div>

Once the the plugin is installed, the first device to create is the Coordinator device (see Coordinator Device in the Devices section).

---

### Zigbee Devices

 At the time of writing, Zigbee2mqtt supports **2786** devices from **359** different vendors.

The plugin supports a wide range of the most common Zigbee device types supported by Zigbee2mqtt.

Inevitably, the plugin doesn't suport them all. If a device isn't supported, then a request can be made in the Indigo forum.

---

### MQTT Explorer

Whilst optional and not required, users involved in the plugin beta testing have found it very useful to install the **MQTT Explorer App** to observe the MQTT messages flowing to and from the MQTT Broker. It is available on the Apple App Store or from [here](https://mqtt-explorer.com).
