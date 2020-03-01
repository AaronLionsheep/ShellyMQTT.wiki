This serves as a quick way to get a Shelly device added into Indigo. This assumes that you already have the Shelly device setup and connected to an MQTT broker.

# Setup the MQTT Broker Device
This plugin requires [FlyingDiver's MQTT-Connector](http://www.indigodomo.com/pluginstore/211/) plugin. Ensure that this is already installed. If you already have broker device, then this can be reused.

Create a new "MQTT Connector" device with the proper connection settings. This device will handle the communication between the (Indigo) Shelly devices and your MQTT Broker.

# Create a Trigger
Shelly devices use MQTT topics generously. Different pieces of data are published to multiple topics instead of a single JSON payload on a single topic. This makes it difficult for the Shims plugin to gather the correct data.

A Shelly device, by default, has a static portion of all topics that are used.
ex:
* `shellies/shellyswitch25-76D77A`/command
* `shellies/shellyswitch25-76D77A`/relay/0
* `shellies/shellyswitch25-76D77A`/relay/0/command
* `shellies/shellyswitch25-76D77A`/relay/0/energy
* ...

For this device you can see that `shellies/shellyswitch25-76D77A` is the "root" of all MQTT topics. This is what is used to identify each Shelly device since these _should_ be unique. Since a Shelly publishes to many topics, the plugin manages which topics need to be subscribed to. However, a trigger still needs to be created to queue these messages as they come in.

1. In Indigo, create a new Trigger of type "MQTT Connector Event".
2. This guide will assume the default MQTT structure of Shelly devices (`shellies/<model>-<deviceid>/.....`) and a single trigger will handle messages coming in from **any** Shelly device. To do this, trigger on the event "Topic Component Match".
3. Select the correct Broker device that the Shelly devices are connected to.
4. For the first match part, choose "Match" from the Match Types and type "shellies" into the Match String. (Don't forget to click "Add Match")
5. Since we want **any** Shelly device, we will now match on anything. Choose "Any (wildcard)" from the Match Types and then click "Add Match".

The "Topic Strings for Match" area should show
```
Match: shellies
Any:
```

Make sure that "Queue Message" is checked in order for this trigger to queue the incoming MQTT messages for the plugin to process. The message type is important, but this can be easy. Depending on your trigger setup, you may want to have a message type for each individual device. (Indigo devices will specify a message type that they can consume). If you have 10 Shelly devices all publishing to `shellies/....` with the trigger described above (matching on `shellies/<ANY>`), then you could create a "global" message type of "shellies". This could be a lot of unnecessary communication since sending an "ON" command to a single shelly device would also be consumed (but not acted on) by EVERY other Indigo Shelly device. This could cause problems with larger amount of shellies, so depending on your setup you may need to make triggers match with more granularity and have multiple message types.

For the sake of demonstration, the message type of "shelly" would be appropriate.

Note: Anytime a message comes in from a device, Indigo will say that this trigger has been executed. This doesn't seem bad, but a simple status request might get 3-5 separate messages back for a single device. This can make the logs look "ugly", so I recommend that "Hide trigger executions in Event Log" is checked in the "Edit Trigger" window.

