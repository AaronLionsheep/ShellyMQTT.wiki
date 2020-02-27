
# Shelly 1
A single relay device that can be turned on or off.

### Subscribe:
- `<TOPIC_ROOT>/relay/0` will report `on` and `off` to indicate the state of the relay.
- `<TOPIC_ROOT>/input/0` will report the value of the `SW` terminal state.
- `<TOPIC_ROOT>/longpush/0` will report the `longpush` state as `0` or `1`.

### Publish:
- `<TOPIC_ROOT>/relay/0/command` accepts `on`, `off`, and `toggle` to control the relay.

# Shelly 1PM
This is a Shelly 1 with the addition of more data being reported back. It is a single relay that also reports energy/power usage and internal temperatures.

### Subscribe:
- `<TOPIC_ROOT>/relay/0` will report `on` and `off` to indicate the state of the relay.
- `<TOPIC_ROOT>/input/0` will report the value of the `SW` terminal state.
- `<TOPIC_ROOT>/longpush/0` will report the `longpush` state as `0` or `1`.
- `<TOPIC_ROOT>/relay/0/power` will report instantaneous power in watts.
- `<TOPIC_ROOT>/relay/0/energy` will report the energy in watt/minutes. NOTE: This value will reset to 0 after a shutdown or reboot.
- `<TOPIC_ROOT>/temperature` will report the internal temperature in Celsius.
- `<TOPIC_ROOT>/temperature_f` will report the internal device temperature in Fahrenheit.
- `<TOPIC_ROOT>/overtemperature` will report `1` when the drive has overheated and `0` under normal operation.

### Publish:
- `<TOPIC_ROOT>/relay/0/command` accepts `on`, `off`, and `toggle` to control the relay.

# Shelly 2.5
Test

## Relay Mode

## Roller Mode