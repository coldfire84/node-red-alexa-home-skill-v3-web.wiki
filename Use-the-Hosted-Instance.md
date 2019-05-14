> The hosted instance is run/ funded by me personally. It's a reasonable endeavours affair in that I offer no warranty (or SLA) around its availability nor around any impact that its lack of availability may cause you. You consume this service at your own risk.

You can donate towards the running costs of the hosted service:

[<img src="https://www.paypalobjects.com/en_GB/i/btn/btn_donate_LG.gif">](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=A2F2KF4GKKXT6&currency_code=GBP&source=url)

To get up and running you need to complete the following actions - **note I currently need your email address to add access to the skill, this is simply because the skill is still in development.**

## Alexa
1. The Amazon Skill is now Released/ LIVE:
    * Open Alexa App
    * Browse to Skills and Games
    * Search for "Node-RED Smart Home Control"
    * Link your account!
2. [Create an account on the Node-RED bridge](https://red.cb-net.co.uk/newuser)
3. Link the skill with your Amazon account via the Alexa App
4. [Define devices on the Node-RED bridge](https://red.cb-net.co.uk/devices)
5. Discover devices in the Alexa App/ using the "Alexa, discover devices" voice command
6. Install [Node-RED nodes](https://www.npmjs.com/package/node-red-contrib-alexa-smart-home) for the bridge add-on either:
    * Using the command: ```npm i node-red-contrib-alexa-smart-home```
    * Using the palette look for "node-red-contrib-alexa-smart-home"
7. Configure Flows within Node-RED, there are examples in the Wiki - you'll need to define a configuration, ensure you use the following hostnames for Web API and MQTT:
    * **MQTT hostname**: mq-red.cb-net.co.uk
    * **Web API hostname**: red.cb-net.co.uk

# Google Assistant
1. [Request extension of the skill to your Google account](mailto:node-red@cb-net.co.uk) - please ensure you advise whether you want Google Assistant, Alexa or both - supplying your Amazon Account email address/ Google account email address respectively.
2. [Create an account on the Node-RED bridge](https://red.cb-net.co.uk/newuser)
3. Browse to: https://console.actions.google.com/project/node-red-208520/simulatorcreate?isDeepLink
4. Link your account Node-RED Smart Home Control account with your Google account via Google Home App:
    * Open the Google Home App
    * Hit Account icon (bottom right)
    * Under Account go to Settings
    * Under Settings go to Assistant
    * Under Assistant go to Home Control
    * Under Home Control open top-left menu and select "Manage account"
5. [Define devices on the Node-RED bridge](https://red.cb-net.co.uk/devices)
6. Install [Node-RED nodes](https://www.npmjs.com/package/node-red-contrib-alexa-smart-home) for the bridge add-on either:
    * Using the command: ```npm i node-red-contrib-alexa-smart-home```
    * Using the palette look for "node-red-contrib-alexa-smart-home"
7. Configure Flows within Node-RED, there are examples in the Wiki - you'll need to define a configuration, ensure you use the following hostnames for Web API and MQTT:
    * **MQTT hostname**: mq-red.cb-net.co.uk
    * **Web API hostname**: red.cb-net.co.uk