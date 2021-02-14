There are a handful of events exposed to Indigo which can be triggered on. These can be found under the trigger type of "ShellyMQTT Event" and include:

- [Any Overpower](#any-overpower)
- [Device Overpower](#device-overpower)
- [Input Events](#input-events)
- [Any Low Battery](#any-low-battery)
- [Device Low Battery](#device-low-battery)


## Events
### Any Overpower
This event is fired anytime a Shelly device draws too much power and goes into the overpower state.

### Device Overpower
This event requires that you select a ShellyMQTT device and fires when the chosen device goes into an overpower state.

### Input Events
There are a handful of events to aid in the detection of complex button presses, such as a short press immediately followed by a long press.

### Any Low Battery
This event fires anytime a battery operated device reports a battery level below the defined threshold (configurable in the plugin settings).

### Device Low Battery
This event requires that you select a ShellyMQTT battery-powered device and fires when the battery level falls below the configured threshold.