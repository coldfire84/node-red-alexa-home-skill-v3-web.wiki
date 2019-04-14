## General Questions

### Why am I being Rate-Limited?
The answer here is simply cost. All Alexa "get state" commands are passed via an cloud-based service (AWS Lambda) that is chargeable **per-execution.** This means that every time the Alexa App checks the status of your device (every 2.5 seconds) there is potentially a cost incurred. Amazon Web Services include a limited number of "free" executions, so by rate limiting I can ensure more people benefit from the service without charging for access.

### How do I get Access?
* There are no access "requirements" to join the beta test, just follow the instructions below:
  * As the skill is still in development you have to request access to the beta test. Follow [these instructions](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Use-the-Hosted-Instance) to get setup.
  * No email from Amazon with a link to the skill? [Click here](https://skills-store.amazon.com/deeplink/tvt/dda8f0e01b0be96d5a855b537a2c80ca195471b2c09b2f94d8edcd64d7a897cd28f27739049ed2496d703aa35cf7ca81232719b985489646cc01afa61beb82e6bb0f3d5848260d39e8193ebcece33a23f4ef03230a030e56022596000624b4c24856b2f3319bb575a63098af52df9aca) to link your Amazon Account.

### How do I configure Node-RED?
* Install the Node-RED nodes following [these instructions.](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Example-Flows-and-Node-Outputs#install-node-red-nodes)
* Craft some flows, using the [Concept Flows](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Example-Flows-and-Node-Outputs#basic-configuration) and example [Node Outputs](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Example-Flows-and-Node-Outputs#default-node-outputs) to help you get started.

### How do I host my own instance?
* Follow [these instructions.](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own)

### Why would I host my own instance?
* The primary reason is that the hosted instance comes with no service level, warranty or guarantee around availability. If you chose to host, create your skill in the Alexa Developer console, just don't publish it / create a beta test as this will only create confusion!