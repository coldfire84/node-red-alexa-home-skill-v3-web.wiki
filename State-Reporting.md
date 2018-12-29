> This section is being updated in preparation of a feature release

## Generate State Data
Assuming you have already configured flows (that include the State node) for your devices, state reporting requires that you:
1. Enable State Reporting on the device(s) you have defined on the Node-RED Bridge
2. Re-run device discovery (via the command "Alexa, discover devices")
3. "Dummy" state data is created against all devices, you'll need to execute commands/ update the device state to reflect the actual state of your device.

***
This section no longer applies.

~3. Generate State data for *all* of the capabilities you configured for the device, you can generate this state data by either:~
    * ~Using Alexa voice comamnds (easiest method)~
    * ~Using MQTT Out/ another mechanism to input state data into the Node-RED bridge~

~**I'll reiterate, ensure you generate state for all capabilities you have enabled for the device.** If you only generate some of the data for the capabilities you enable, the Alexa App will still report errors for the device. Examples on how to get this working:~

| Device Type | Capabilities | Required State Data | Commands |
|---|----|----|----|
|Smart Switch/ Smart Plug | PowerController | On/ Off | Alexa, turn on \<device name\> |
|Smart Bulb w/ Colour | PowerController, ColourController| On/ Off and Colour | Alexa, turn on \<device name\>, Alexa, set \<device name\> to green |
|Smart Bulb w/ Colour Temperature | PowerController, ColourTemperatureController | On/ Off and Colour Temperature | Alexa, turn on \<device name\>, Alexa, set \<device name\> to warm white|
|Thermostat | ThermostatController | Temperature, Thermostat Mode | Alexa, set \<device name\> to 22 degrees |

## Troubleshooting State in Alexa App
If you fail to generate all of the required state data the Alexa App will report "device is not responding" or similar errors.

To resolve this:
1. Confirm you have enabled state reporting
2. Review the capabilities you have enabled for the device
3. Ensure you have generated state data for **all** of the enabled capabilities

Still not working? [Raise an issue.](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/issues)

## Request Limiting
The State Reporting API is rate limited as the Alexa App will poll an endpoint every 3 seconds when open. To minimise impact to the service and its running costs a rate limit is in effect on the state reporting API. This limit will not impact the **gross-majority** of users.