## This Section Needs Refreshing
**Following release of GHome API this section is due an overhaul.**

***


### AWS Lambda Function Changes
Extend command directive to include new namespace, look for:
```
// Device-specific directives
```
Consider if there is any pre-evaluation you want to take place, such as comparing current vs new temperature, look for:
```
// Pre-evaluation checks
```
Modify the discover function to return the correct JSON code, as-per the Amazon specification, look for:
```
// Discover Function
```
Modify the command function to return the correct JSON code, as-per the Amazon specification, look for:
```
// Command Function
```
Update Lambda code/ save on AWS.

### Web Service Changes

#### index.js Changes
Modify replaceCapability function to include necessary discovery response, look for:
```
// Replace Capability function, replaces 'placeholders' stored under device.capabilities in mongoDB with Amazon JSON
```
Modify setstate function to include required state/ payload attribute assignment, look for:
```
// Set State Function, sets device "state" element in MongoDB based upon Node-RED MQTT 'state' message
```
Modify getstate API endpoint, add correct State Report JSON based on short-hand capability stored in MongoDB look for:
```
// Get State API, gets device "state" element from MongoDB, used for device status review in Alexa App
```
#### device-modal.ejs
Modify to include new checkbox for capability:
```
<div class="row" align="justify">
	<div class="col-sm">
		<fieldset class="form-group" id="capabilityType">
			<legend>Capabilities</legend>
```
Modify to include new Alexa App Icon (if necessary):
```
<div class="col-sm">
<fieldset class="form-group">
	<legend>Alexa App Icon</legend>
```

#### devices.ejs
Modify checkCapability function to include necessary logic to:
* Auto-assign correct icon (based on Capability Name)
* Prohibit additional selections (if necessary)
```
function checkCapability(check) {
```
Modify generateState function if this capability has a retrievable state
```
function generateState(deviceState) {
```
#### Misc
Create 60x40 icon, with the same name as capability checkbox id/ value.

### Node-Red-Contrib Changes
Modify Command Node "command" function, specifically switch statements for directive names, look for:
```
// Command Node Command Function
```
```Note that msg.payload should always contain the target state/ operation.```

Update Config Node 'updateState' function to include new state payload element(s) as-per Amazon JSON specification, look for:
```
// Config Node Update State
```
Modify Set State Node function, look for:
```
// Set State Node On Input Function
```
You'll need to modify the Command Node payload assessment, look for:
```
// Handle AlexaHome output
```
Plus modify the general payload handler, look for:
```
// Set State Payload Handler
```