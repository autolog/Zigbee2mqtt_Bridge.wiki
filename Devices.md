# Devices

There are three categories of devices that can be defined for the plugin:

1. [Zigbee Coordinator Device](#zigbee-coordinator-device)
2. [Zigbee Device](#zigbee-device)
4. [Zigbee Group Device](#zigbee-group-device)

***

## Zigbee Coordinator Device

### ZC Overview

### ![img_zigbee_coordinator](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee_coordinator.png)

The Zigbee Coordinator device is the controlling link between the plugin and Zigbee2mqtt. It is where you define the connection to MQTT, view Zigbee devices and their properties and set MQTT message logging options for devices.

The *Edit Device Settings* dialogue has three sections, selectable from a pulldown, namely:

- [ZC MQTT](#zc-mqtt)
- [ZC Zigbee Devices Information](#zc-zigbee-devices-information)
- [ZC Zigbee Devices Information](#zc-zigbee-devices-information)

---

### ZC MQTT

This section is shown when the device is first created and is used to define the connection details to the MQTT broker.

#### ![img_zigbee_coordinator_mqtt](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee_coordinator_mqtt.png)

| Field                    | Description                                                  |
| ------------------------ | ------------------------------------------------------------ |
| Section                  | MQTT                                                         |
| MQTT Client Prefix       | Any valid string of your choice. The device Id will be appended to make it unique. |
| MQTT Protocol            | MQTTv311 recommended and is the default as this is required to work with the Indigo MQTT Broker plugin. |
| MQTT Broker Ip Address   | Should be the same IP addreess as used by Zigbee2mqtt.       |
| MQTT Broker Port Address | Typically 1883 which is the default if not changed in the MQTT broker setup. |
| MQTT Username            | Only required if the MQTT broker is protected by a username and password |
| MQTT Password            | Only required if the MQTT broker is protected by a username and password. |
| Zigbee2mqtt Root Topic   | The root topic used by Zigbee2mqtt when publishing to the MQTT broker. Default is 'zigbee2mqtt'. |

---

### ZC Zigbee Devices Information

This section is selectable if you want to see what zigbee devices Zigbee2mqtt is controlling. The list is independant of any devices setup in Indigo.

#### ![img_zigbee_coordinator_zigbee_devices_information](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee_coordinator_zigbee_devices_information.png)

| Field             | Description                                                  |
| ----------------- | ------------------------------------------------------------ |
| Section           | Zigbee Devices                                               |
| Zigbee Device     | Select a Zigbee device from the pull-down list of Zigbee devices to show its details |
| Filter Selection  | Filters the Zigbee Device pull-down list by: **All**, **Allocated to an Indigo Device** or **Available for Allocation**. |
| Vendor            | Selected Zigbee device vendor                                |
| Model             | Selected Zigbee device model                                 |
| Hardware          | Selected Zigbee device hardware                              |
| Device Properties | The Zigbee properties that Zigbee2mqtt exposes are listed here. Orange coloured for properties supported by the plugin. Red coloured if the property isn't supported by the plugin, these tend to be the less common and better handled via the Zigbee2mqtt Web UI. |



---

### ZC Filter Zigbee Device Logging

This section is the default displayed subsequent to having set up the MQTT connection details. 

#### ![img_zigbee_coordinator_filter](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee_coordinator_filter.png)

| Field                | Description                                                  |
| -------------------- | ------------------------------------------------------------ |
| Section              | Filter Zigbee Device Logging                                 |
| Filter               | You can use CMD-Shift to select multiple Zigbee devices to log. Selecting **-- Don't Log Any Devices --** will take priority regardless as to whether any other device is selected. Likewise, selecting  **-- Log All Devices --** will take the next priority regardless as to whether any other device is selected. Finally selecting one or more Zigbee devices will log the MQTT messages received for the selected device(s) from the MQTT Broker in the Indigo standard debug green colour. Any messages the plugin publishes for a logged device will be logged using the Indigo standard warning orange colour. This is so that it is easy to differentiate between MQTT messages being sent and received. |
| **<u>IMPORTANT</u>** | Fot the logging to happen, the main plugin config has to have **MQTT Topic Logging Messages** set as the logging level. |

##### Example Logging output

![img_zigbee_logging_example](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee_logging_example.png)

---

## Zigbee Device

### ZD Overview

Zigbee devices can be associated with the following device types defined by the plugin:

| Device Type           | Primary | Secondary | Notes                                                |
| --------------------- | :-----: | :-------: | ---------------------------------------------------- |
| Acceleration          |         |     ✅     |                                                      |
| Blind / Shade         |    ✅    |           |                                                      |
| Contact Sensor        |    ✅    |           |                                                      |
| Dimmer (Light)        |    ✅    |           | Colour supported                                     |
| Humidity Sensor       |    ✅    |     ✅     |                                                      |
| Illuminance           |    ✅    |     ✅     |                                                      |
| Motion Sensor         |    ✅    |     ✅     |                                                      |
| Multi-Outlet (Socket) |    ✅    |     ✅     | Four additional outlets. Power and Energy Supported. |
| Multi-Sensor          |    ✅    |           |                                                      |
| Outlet                |    ✅    |           | Power and Energy Supported.                          |
| Presence Sensor       |    ✅    |     ✅     |                                                      |
| Pressure Sensor       |         |     ✅     |                                                      |
| Radar Sensor          |    ✅    |           |                                                      |
| Scene (Button)        |    ✅    |           |                                                      |
| Temperature Sensor    |    ✅    |     ✅     |                                                      |
| Vibration Sensor      |    ✅    |           |                                                      |
| Voltage Sensor        |         |     ✅     |                                                      |

Start by creating a new **Zigbee2mqtt Bridge** device and selecting the type of Indigo device to be created, which will be one of the device types listed in the **Primary** column above. You will be presented with a configuration dialogue separated into four areas, namely:

| Area               | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| Zigbee Coordinator | Select Zigbee coordinator                                    |
| Zigbee Device      | Select and setup details for the Indigo Zigbee device        |
| Properties         | Select which of the Zigbee device's properties you wish to map to Indigo states |
| Logging            | Set whether logging to the Indigo Event Log should happen    |



Example Configuration dialogue:

<div align="left"><img src="https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_configure_device.png" alt="Device Configuration Dialogue"></div>

### ZD Zigbee Coordinator

| Field              | Description                                                  |
| ------------------ | ------------------------------------------------------------ |
| Zigbee Coordinator | Likely to be only one. The plugin can can work with more thanone instance of Zigbee2mqtt if required, hence allowing multiple coordinators. |

### ZD Zigbee Device

| Field                     | Description                                                  |
| ------------------------- | ------------------------------------------------------------ |
| Zigbee Device             | The *friendly name* defined in the Zigbee2mqtt Web UI. Note that the plugin can handle a *friendly name* containing sub-topics eg. *topic-a/sub-topic-b/sub-topic-c* etc. The example shows the first topic being a room and the second topic being the device. |
| Vendor                    | Zigbee device vendor                                         |
| Model                     | Zigbee device Model                                          |
| Hardware                  | Zigbee device Hardware                                       |
| Description               | The user setup description from the main Zigbee2mqtt web UI. This can be formatted as text or user defined json with user defined keys. The example shows json containg keys of Room and Use. |
| Update Indigo Notes       | If this is checked, then the plugin will update the Indigo Notes (Device Description field) with the contents of the Description field. If the filed contains json, then each key \| value pair will be output on a new line. |
| JSON UI Key               | If the Description field contains JSON data, then you scan elect which key\|value pair should be displayed on the first line. This is so you can choose the key\|value pair to show in the Notes field in the main Indigo UI (as only one line is shown). |
| Derived Name              | This name is derived from the friendly name, substituting the topic '/' separator with a ' - '. So a topic of 'Zigbee2mqtt/Living Room/Temperature Sensor 1' becomes 'Living Room - Temperature Sensor 1'. |
| Update Indigo device Name | If this is checked, the device name of the the device being created will be updated withthe value of the Derived Name field. If this results in a duplicate name, the device name will be m,ade unique by appending a number to the name to make it unique. If the device will be saved with associated secondary devices (see later) then the name will be cascaded to the secondary devices with the secondary device type appended. |
| Refresh Zigbee Device     | Clicking the Refresh button will refresh the details of the Zigbee device being edited. |

---

### ZD Properties

The Properties are will contain a list of all properties that the plugin supports for the device. Select the properties that you wish to make visible as states in Indigo. Some states are mandatory (e.g. on|off and brightness for an Indigo dimmer device).

Each device will include non-optional states of:

| State             | Description                                                  |
| ----------------- | ------------------------------------------------------------ |
| last_seen         | The date and time the device was last seen by Zigbee2mqtt e.g. **2023-03-07 10:48:47** |
| topicFriendlyName | The friendly name of the Zigbee Devices as recorded in the Zigbee2mqtt Web UI e.g. **Living Room/Temperatyure Sensor 1** |

Each property will contain one or more of the following attributes depending on property type:

| Attribute                     | Description                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| Property Name                 | The name of the Indigo state associated with a Zigbee property |
| Indigo Device / State         | Select one of up to three options from the pulldown list:<br />• Primary Device - Main UI State<br />• Primary Device - Additional State<br />• Secondary Device<br />Note that depending on state, options may be limited. |
| '*State*' Units               | User definable units of the state e.g. kWh, Lux, mBar etc    |
| '*State*' Decimal Places      | Decimal places to be applied to the state:<br />• None (e.g. 1<br />• One [e.g. 1.2]<br />• Two [e.g. 1.23]<br />• Three [e.g. 1.234]<br />Typically voltage might be reported as a raw value of 3100 which should be recorded and displayed as 3.1 Volts (achieved by selecting '*Three [e.g. 1.234]*') |
| Temperature Units             | Units of the state (with options to convert):<br />• Centigrade [ºC]<br />• Fahrenheit [ºF]<br/>• Convert ºC > ºF<br/>• Convert ºF > ºC |
| Minimum Reporting Power Level | Sets the level where reporting won't be done, unless change is to zero. So for example, if an always on outlet with no load attached reports a fluctuating base load around ±2 watts, setting this level to e.g. 4 means that the load has to be 4 or more to get logged. |
| Reporting Power Hysteresis    | Allows fluctuation around a load. Setting it to e.g. 4 and with a load of 150 watt , the load would have to change to 147 watts or less or 153 watts or more to get logged. |

---

### ZD Logging

| Attribute                                      | Description                                                  |
| ---------------------------------------------- | ------------------------------------------------------------ |
| Hide '*state*' message broadcasts in Event Log | Option will only be shown for enabled properties. Check the option to hide the state change broadcasts. |

---

## Zigbee Group Device

### ZG Overview

Zigbee2mqtt related information on Zigbee Groups is available [here](https://www.zigbee2mqtt.io/guide/usage/groups.html)

You define groups in the Zigbee2mqtt Web UI. You can then use these Indigo Group devices to control Zigbee groups e.g. turn off all lights defined in a group.

To control the group via Indigo, you can create one of two group type devices.

### ZG Zigbee Group Dimmer

#### ![img_zigbee_group_dimmer](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee_group_dimmer.png)

| Field              | Description                                        |
| ------------------ | -------------------------------------------------- |
| Zigbee Coordinator | Select Zigbee coordinator                          |
| Zigbee Group       | Select Zigbee Group                                |
| Color              | Check to provide Color support                     |
| Color Temperature  | Check to provide Color tempearture (White) support |



### ZG Zigbee Group Relay

#### ![img_zigbee_group_relay](https://github.com/autolog/Zigbee2mqtt_Bridge/blob/main/wiki_images/img_zigbee_group_relay.png)

| Field              | Description               |
| ------------------ | ------------------------- |
| Zigbee Coordinator | Select Zigbee coordinator |
| Zigbee Group       | Select Zigbee Group       |
