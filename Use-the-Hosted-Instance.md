> The hosted instance is run/ funded by me personally. It's a reasonable endeavours affair in that I offer no warranty (or SLA) around its availability nor around any impact that its lack of availability may cause you. You consume this service at your own risk.

You can donate towards the running costs of the hosted service:

[<img src="https://www.paypalobjects.com/en_GB/i/btn/btn_donate_LG.gif">](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=A2F2KF4GKKXT6&currency_code=GBP&source=url)

To get up and running you need to complete the following actions - **note I currently need your email address to add access to the skill, this is simply because the skill is still in development.**

## Service Hostnames are Changing
You need to ensure that un-link and re-link your Amazon Account if you used the service prior to 20/01/2019.

Please ensure your Node-RED nodes are configured to use the following hostnames for Web API and MQTT:
  * **MQTT hostname**: mq-red.cb-net.co.uk
  * **Web API hostname**: red.cb-net.co.uk

![Edit Account](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/raw/development/static/images/modify-hostnames1.png)

![Edit Hostnames](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/blob/development/static/images/modify-hostnames2.png?raw=true)

You'll need to use the latest [node-red-contrib](https://www.npmjs.com/package/node-red-contrib-alexa-smart-home) to make this change.

## Google Assistant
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

## Alexa
1. [Request extension of the skill to your Amazon account/ link your Amazon Account](mailto:node-red@cb-net.co.uk) - please ensure you advise whether you want Google Assistant, Alexa or both - supplying your Amazon Account email address/ Google account email address respectively. **Once you have received confirmation the skill has been extended to your account**:
    * Open Alexa App
    * Browse to Skills and Games
    * Under "Your Skills" move the carousel along to "Dev" / or where it shows "Enabled" hit the down arrow and select "Dev" - you should find the "Node-RED Smart Home Control" skill listed there
    * Can't find an email from Amazon with your invite? [Use this link on your mobile device.](https://skills-store.amazon.com/deeplink/tvt/c1ade4129f301c80a6fc9a7499108ee0fe70b1b3a2a592870720eb4ae76b93fea1008d1190f3e85e7151c24f8f8f07eb735e28e7005be345da956487a7c68b324bd7f55b8a851b9489ea8e909b6018d9c902dd2ff69a65079f78e1669f846a570ba8ae4059d0048ba5d67af658f9f8bf)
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