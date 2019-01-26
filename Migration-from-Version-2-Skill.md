The Node-RED add-ons/ nodes for the [original API version 2](https://alexa-node-red.bm.hardill.me.uk/) and version 3 Home Skill can co-exist, *but your existing flows will need to be modified if you want them to use the v3 bridge*. 

You are able to try new flows, using the API version 3 skill nodes alongside the API version 2 skill, prior to moving your devices.

A typical migration path would look like:
1. Follow initial setup instructions, either using the [hosted service](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Use-the-Hosted-Instance) or [deploy your own](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own)
2. (Re)define your devices in the version 3 bridge - you'll need different names if co-existing with API version 2 skill
3. Assess v3 Node output/ impact to current flows - namely response nodes change to msg.acknowledge from msg.payload plus the addition on State nodes with the required function nodes to handle input from outside of the pre-defined Alexa Home Skill nodes
4. Replace v2 Nodes with v3 Nodes, removing devices from the v2 bridge and the Alexa App

Note, the services do not share any data, so you must create a new account on the v3 bridge/ define your devices.