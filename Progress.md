# :construction: Work in progress :construction:

The objective of this section is to provide details of the implementation and monitor the progress that is being made.

Knocki developers do not provide any open APIs at this time.

This repository therefore constitutes a first implementation step but currently requires advanced configurations in the Knocki application (manual LAN/WAN requests).

Additionally, sensors that are considered for integration but not currently accessible are implemented as inert stubs.

## Entities

| Entity                                    | Category        | Description                                                                                                                                    |
|-------------------------------------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `sensor.knocki_<device_name>_battery`     | Stub            | The battery percentage of the device                                                                                                           |
| `sensor.knocki_<device_name>_sensitivity` | Not Implemented | Ajust the device [sensitivity](https://support.knocki.com/hc/en-us/articles/4409604113811-How-do-I-adjust-the-sensitivity-of-my-Knocki-device) |
| `switch.knocki_<device_name>_sensor_mode` | Not Implemented | Enable/disable the  [Sensor Mode](https://support.knocki.com/hc/en-us/articles/360012564213-Sensor-Mode)                                       |
| `switch.knocki_<device_name>_sleep_mode`  | Stub            | Enable/disable the [Sleep Mode](https://support.knocki.com/hc/en-us/articles/360012565493-Sleep-Mode)                                          |
| `switch.knocki_<device_name>_turbo_mode`  | Stub            | Enable/disable the  [Turbo Mode](https://support.knocki.com/hc/en-us/articles/360009038873-Turbo-Mode)                                         |


## Event

The current implementation from the `develop` branch is based on a LAN/WAN request sent from the Knocki device to a Home Assistant webhook created by the Knocki integration that will update an event `event.knocki_<device_name>_knock`

You must setup your Knocki device to send the appropriate request that matches the device name and the gesture trigger. The device name is the slug used by the above entities (ie: on_conference_table for a "On Conference Table" device).

LAN request | WAN request
:---:|:---:
<image src="https://github.com/JimmyTournemaine/ha-knocki/assets/11500953/789ba573-7c00-4121-b00d-e74d410ab43c" width="300"/>|<image src="https://github.com/JimmyTournemaine/ha-knocki/assets/11500953/5c252ad6-72b5-4e74-af91-ab7206579493" width="300"/>

_Note: LAN HTTP also define a JSON body `{"gesture": "3taps"}` but the application does not display it on "Edit gesture" page._

The webhook accept both POST and PUT requests and allow the same gestures as the Knocki mobile application:
* `3taps`
* `4taps`
* `5taps`
* `6taps`
* `2taps_2taps`
* `2taps_4taps`
* `2taps_5taps`
* `2taps_3taps_2taps`
* `2taps_3taps_3taps`
* `2taps_3taps_4taps`

