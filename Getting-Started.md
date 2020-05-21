## Prerequisites
Have your shelly device connected to your WiFi network and connected to an accessible MQTT Broker.

## Setup the MQTT Broker Device
This plugin requires [FlyingDiver's MQTT-Connector](http://www.indigodomo.com/pluginstore/211/) plugin. Ensure that this is already installed. If you already have broker device, then this can be reused.

Create a new "MQTT Connector" device with the proper connection settings. This device will handle the communication between the (Indigo) Shelly devices and your MQTT Broker.

## Create a Trigger
Shelly devices use MQTT topics generously. Different pieces of data are published to multiple topics instead of a single JSON payload on a single topic. This makes it difficult for the Shims plugin to gather the correct data.

A Shelly device, by default, has a static portion of all topics that are used.
ex:
* `shellies/shellyswitch25-76D77A`/command
* `shellies/shellyswitch25-76D77A`/relay/0
* `shellies/shellyswitch25-76D77A`/relay/0/command
* `shellies/shellyswitch25-76D77A`/relay/0/energy
* ...

For this device you can see that `shellies/shellyswitch25-76D77A` is the "root" of all MQTT topics for this specific device. This is what is used to identify each Shelly device since these _should_ be unique. Since a Shelly publishes to many topics, the plugin manages which topics need to be subscribed to. However, a trigger still needs to be created to queue these messages as they come in.

**The trigger we will create:**

![Screen Shot 2020-03-01 at 1 55 51 PM](https://user-images.githubusercontent.com/3443748/75631851-684fcf80-5bc4-11ea-8e79-f6fe32079247.png)

1. In Indigo, create a new Trigger of type "MQTT Connector Event".

2. This guide will assume the default MQTT structure of Shelly devices (`shellies/<model>-<deviceid>/.....`) and a single trigger will handle messages coming in from **any** Shelly device. To do this, trigger on the event "Topic Component Match".

3. Select the correct Broker device that the Shelly devices are connected to.

4. For the first match part, choose "Match" from the Match Types and type "shellies" into the Match String. (Don't forget to click "Add Match")

5. Since we want **any** Shelly device, we will now match on anything. Choose "Any (wildcard)" from the Match Types and then click "Add Match".

6. Make sure that "Queue Message" is checked in order for this trigger to queue the incoming MQTT messages for the plugin to process.

7. The message type is important, but this can be easy. Depending on your trigger setup, you may want to have a message type for each individual device. (Indigo devices will specify a message type that they can consume). If you have 10 Shelly devices all publishing to `shellies/....` with the trigger described above (matching on `shellies/<ANY>`), then you could create a "global" message type of "shellies". This could be a lot of unnecessary communication since sending an "ON" command to a single shelly device would also be consumed (but not acted on) by EVERY other Indigo Shelly device. This could cause problems with larger amount of shellies, so depending on your setup you may need to make triggers match with more granularity and have multiple message types.

For the sake of demonstration, the message type of "shelly" would be appropriate.

**Note:** Anytime a message comes in from a device, Indigo will say that this trigger has been executed. This doesn't seem bad, but a simple status request might get 3-5 separate messages back for a single device. This can make the logs look "ugly", so I recommend that "Hide trigger executions in Event Log" is checked in the "Edit Trigger" window.

## Adding a Device
Identify which Shelly device you have. Check the Supported Devices page to make sure your device is compatible.

1. Create a new device in Indigo.

2. For "Type" choose "ShellyMQTT".

3. Choose the appropriate Model from the Models list.

_In the Device Configuration Window_

4. Click the "Discovered Devices" dropdown to see if your new device has already been discovered by the plugin. Selecting a device in this list will populate data for the Broker device and MQTT Topic Root that is outline in steps 5 and 6. Steps 5 and 6 can be skipped after selecting a device from this list.

5. Select the appropriate Broker device that you created earlier (The broker that your Shelly is connected to)

6. Enter the "MQTT Topic Root" as discovered for your device. _See [Create a Trigger](#create-a-trigger) for an example of this._

7. Enter the message type that this shelly will respond to. This corresponds to the message type of the trigger. If you decide to make a trigger for each device, then the message type would be unique(*) across indigo devices. 

8. Remaining settings are model-specific, so visit the [Shelly Model Information](https://github.com/HackintoshMan/ShellyMQTT/wiki/Shelly-Model-Information) page for details about the settings for your specific model.

(*) A special case is the Shelly 2.5 as a single physical device is represented as 2 devices in Indigo. This device is basically two Shelly 1PM's in a single enclosure. The Indigo Shelly 2.5 device allows you to select channel 0 or 1 to control, so you could create two separate devices for channel 0 and channel 1. These devices would share the same trigger and message type.

**An example of a created device:**

![Screen Shot 2020-03-01 at 1 56 54 PM](https://user-images.githubusercontent.com/3443748/75631860-86b5cb00-5bc4-11ea-8747-091d12160652.png)