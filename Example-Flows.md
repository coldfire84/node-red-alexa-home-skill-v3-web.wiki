In order for Alexa to show the correct state within the Alexa App you need to put a State Node at the end of your flow. If you are only using Alexa to control your devices then the default and state nodes alone are sufficient.

If the device you are controlling has buttons/ a remote control or another interface to control it you will need to find out how to capture those state changes and feed them into the state node. Every automation / endpoint is different, but I have included some examples below.

Have some more you'd like to include? Share the screenshots/ example function code and I'll add them to the Wiki!

## Default Node Outputs
Output varies based upon capability, as below, use these outputs to control your MQTT publishing, HTTP(S), Yamaha AVR nodes etc.
```
PowerController
	msg.command: TurnOn or TurnOff
	msg.payload: ON or OFF

StepSpeakerController
	msg.command: AdjustVolume
	msg.payload: Volume adjustment steps (+/- 10)
	msg.command: SetMute
	msg.payload: ON or OFF

InputController
	msg.command: SelectInput
	msg.payload = Input Name

ThermostatController
	msg.command: SetTargetTemperature
	msg.payload: Desired Temperature
	msg.temperatureScale:  Farenheit or Celsius
	msg.command: SetThermostatMode
	msg.payload: HEAT, COOL               

BrightnessController
	msg.command: SetBrightness
	msg.payload: Percentage
	msg.command: AdjustBrightness
	msg.payload: Brightness Delta

ColorController
	msg.command: SetColor
	msg.payload: Color

ColorTemperatureController
	msg.command: SetColorTemperature
	msg.payload: Color Temperature In Kelvin

LockController
	msg.command: Lock or Unlock
	msg.payload: Locked or Unlocked
```

## PowerController and Brightness Controller
Use to control Smart Switches, Plugs, Bulbs and other devices that need to be turned on and off. You need to include this capability on Smart Bulbs, AVRs etc. The example below controls a Tasmota flashed smart light switch that supports PowerController and BrightnessController functionality.

![PowerController flow example](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/blob/master/static/images/PowerControllerExample.png)

"Handle Power and Brightness Commands" function code below:
```
if (msg.command == "TurnOn" || msg.command == "TurnOff") {
    msg.topic = "cmnd/sonoff-ydm-2/POWER"
    return msg;
}
else if (msg.command == "SetBrightness") {
    msg.topic = "cmnd/sonoff-ydm-2/Dimmer"
    return msg;
}
else if (msg.command == "AdjustBrightness") {
    if (msg.payload > 0) {
        msg.topic = "cmnd/sonoff-ydm-2/Dimmer"
        msg.payload = "+"
        return msg;
    }
    else if (msg.payload < 0) {
        msg.topic = "cmnd/sonoff-ydm-2/Dimmer"
        msg.payload = "-"
        return msg;
    }
}
```
"MQTT > Alexa Home State" function code below. This function builds the message format expected by the state Node based on the MQTT subscription output.
```
var tokens = msg.topic.split("/");
var device = tokens[1];
var element = tokens[2]
var state = msg.payload;

// MQTT POWER State
if (element == 'POWER') {
    return { "payload" : { "state" : { "power" : state } }, "acknowledge" : true };
}

// MQTT Brightness State
if (element == "RESULT") {
    var payloadJSON = JSON.parse(state);
    return { "payload" : { "state" : { "power" : payloadJSON.POWER, "brightness" : payloadJSON.Dimmer } }, "acknowledge" : true }; 
}
```