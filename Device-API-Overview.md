
# Shelly 1
A single relay device that can be turned on or off.

### Subscribe:
- `<TOPIC_ROOT>/relay/0` will report `on` and `off` to indicate the state of the relay.
- `<TOPIC_ROOT>/input/0` will report the value of the `SW` terminal state.
- `<TOPIC_ROOT>/longpush/0` will report the `longpush` state as `0` or `1`.

### Publish:
- `<TOPIC_ROOT>/relay/0/command` accepts `on`, `off`, and `toggle` to control the relay.

# Shelly 1PM
This is a [Shelly 1](#shelly-1) with the addition of more data being reported back. It is a single relay that also reports energy/power usage and internal temperatures.

### Subscribe:
- `<TOPIC_ROOT>/relay/0` will report `on` and `off` to indicate the state of the relay.
- `<TOPIC_ROOT>/input/0` will report the value of the `SW` terminal state.
- `<TOPIC_ROOT>/longpush/0` will report the `longpush` state as `0` or `1`.
- `<TOPIC_ROOT>/relay/0/power` will report instantaneous power in watts.
- `<TOPIC_ROOT>/relay/0/energy` will report the energy in watt-minutes. **NOTE**: This value will reset to 0 after a shutdown or reboot.
- `<TOPIC_ROOT>/temperature` will report the internal temperature in Celsius.
- `<TOPIC_ROOT>/temperature_f` will report the internal device temperature in Fahrenheit.
- `<TOPIC_ROOT>/overtemperature` will report `1` when the device has overheated and `0` under normal operation.

### Publish:
- `<TOPIC_ROOT>/relay/0/command` accepts `on`, `off`, and `toggle` to control the relay.

# Shelly 2.5
A Shelly 2.5 is a dual channel relay device. This has 2 internal relays that can be controlled with 2 different modes: `Relay` and `Roller`.

## Relay Mode
This mode separates the relays individually into channels `0` and `1`. Controls are addressable by relay in this mode.

### Subscribe:
- `<TOPIC_ROOT>/input/<i>` will report the state of `SW<i>` as a `1` or `0`.
- `<TOPIC_ROOT>/longpush/<i>` will report the state of a long-push of `SW<i>` as a `1` or `0`.
- `<TOPIC_ROOT>/temperature` will report the internal device temperature in Celsius.
- `<TOPIC_ROOT>/overtemperature` will report a `1` when the device has reached over-temperature and `0` under normal operation.
- `<TOPIC_ROOT>/relay/<i>` will report the state of `Relay<i>` as `on`, `off`, or `overpower`.
- `<TOPIC_ROOT>/relay/<i>/power` will report the instantaneous power consumption in watts.
- `<TOPIC_ROOT>/relay/<i>/energy` will report the amount of energy consumed in watt-minutes. **NOTE**: This value will reset to `0` after a shutdown or reboot.

### Publish:
- `<TOPIC_ROOT>/relay/<i>/command` accepts `on`, `off`, or `toggle` to control `Relay<i>`.

## Roller Mode
This mode combines the relays into a single interface used to control the direction of a motor. The controls are seen as a single channel, channel `0`.

### Subscribe:
- `<TOPIC_ROOT>/input/<i>` will report the state of `SW<i>` as a `1` or `0`.
- `<TOPIC_ROOT>/longpush/<i>` will report the state of a long-push of `SW<i>` as a `1` or `0`.
- `<TOPIC_ROOT>/temperature` will report the internal device temperature in Celsius.
- `<TOPIC_ROOT>/overtemperature` will report a `1` when the device has reached over-temperature and `0` under normal operation.
- `<TOPIC_ROOT>/roller/0` will report the current state `open` or `close` (while moving) or `stop` when not moving.
- `<TOPIC_ROOT>/roller/0/pos` will report the current position in percent.

### Publish:
- `<TOPIC_ROOT>/roller/0/command` accepts `open`, `close`, `stop`, or `rc`. Sending `rc` will perform the calibration.
- `<TOPIC_ROOT>/roller/0/command/pos` accepts a number between 0 and 100 to set the target position in percent.

# Shelly Dimmer
This is a [Shelly 1PM](#shelly-1pm) with the capability of dimming the connected load.

### Subscribe:
- `<TOPIC_ROOT>/light/0/status` will report the status of the device that includes the current brightness.
- `<TOPIC_ROOT>/light/0/power` will report instantaneous power in watts.
- `<TOPIC_ROOT>/light/0/energy` will report the energy in watt-minutes. **NOTE**: This value will reset to 0 after a shutdown or reboot.
- `<TOPIC_ROOT>/temperature` will report the internal temperature in Celsius.
- `<TOPIC_ROOT>/temperature_f` will report the internal device temperature in Fahrenheit.
- `<TOPIC_ROOT>/overtemperature` will report `1` when the device has overheated and `0` under normal operation.
- `<TOPIC_ROOT>/overload` will report `1` when the device has been overloaded and `0` under normal operation.

### Publish:
- `<TOPIC_ROOT>/light/0/set` accepts a json payload of the form `{"turn" "on/off", "brightness": [0-100]}` to control the load.

# Shelly H&T
This is a small sensor device that reports temperature and humidity.

### Subscribe:
- `<TOPIC_ROOT>/sensor/temperature` will report the temperature in the configured units.
- `<TOPIC_ROOT>/sensor/humidity` will report the humidity in percent.
- `<TOPIC_ROOT>/sensor/battery` will report the battery level in percent.

# Shelly Flood
A small sensor that reports temperature and detects if water is present.

### Subscribe:
- `<TOPIC_ROOT>/sensor/temperature` will report the temperature in the configured units.
- `<TOPIC_ROOT>/sensor/flood` will report `true` when water is detected and `false` otherwise.
- `<TOPIC_ROOT>/sensor/battery` will report the battery level in percent.

# Shelly Door/Window
A small sensor that reports lux and detects if a contact is open or closed.

### Subscribe:
- `<TOPIC_ROOT>/sensor/lux` will report the detected lux value.
- `<TOPIC_ROOT>/sensor/state` will report `opened` when the contact is broken and `closed` when the contacted.
- `<TOPIC_ROOT>/sensor/battery` will report the battery level in percent.