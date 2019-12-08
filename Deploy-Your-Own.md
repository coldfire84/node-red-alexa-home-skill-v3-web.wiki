> Note, **you do not need to build/ host your own environment to consume this service**. 
> Follow [these instructions](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Use-the-Hosted-Instance) to get up and running.

> I offer no warranty (or SLA) around the code/ deployment instructions below, the resulting service availability and any impact that this project may cause you. You build and run this service at your own risk.

You can donate towards the ongoing development of this service:

[<img src="https://www.paypalobjects.com/en_GB/i/btn/btn_donate_LG.gif">](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=A2F2KF4GKKXT6&currency_code=GBP&source=url)

## Contents
* [Install Docker CE](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#create-docker-network)
* [Create MongoDB Instance](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#mongodb-container-account-creation)
* [Create Certificates](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#certificate)
* [Create Mosquitto MQTT Container](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#mosquitto-container)
* [Create Redis Container](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#redis-container)
* [Create NodeJS Container](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#nodejs-webapp-container)
* [Create NGINX Container](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#nginx)
* [Configure Dynamic DNS](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#dynamic-dns)
* [Create AWS Lambda Function](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#create-and-configure-lambda-function)
* [Create Alexa Skill](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#create-and-configure-the-alexa-skill)
* [Configure OAuth](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#configure-web-service-oauth)
* [Firewall Configuration](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#firewall-configuration)
* [Configure Cloudwatch Logging](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#configure-cloudwatch-logs)
* [Configure MongoDB Backups to S3](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#mongodb-backups)

## Install Docker CE
For Ubuntu 18.04 follow this [Digital Ocean guide.](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)

## Create Docker Network
```
sudo docker network create nr-alexav3
```

## MongoDB Container/ Account Creation
Docker image is used for mongo, with ```auth``` enabled.

Required user accounts are created automatically via docker-entrypoint-initdb.d script.
```
sudo mkdir -p /var/docker/mongodb/docker-entrypoint-initdb.d
sudo mkdir -p /var/docker/mongodb/etc
sudo mkdir -p /var/docker/mongodb/data
cd /var/docker/mongodb/docker-entrypoint-initdb.d

export MONGO_ADMIN=<username>
export MONGO_PASSWORD=<password>
export MQTT_USER=<username>
export MQTT_PASSWORD=<password>
export WEB_USER=<username>
export WEB_PASSWORD=<password>

sudo wget -O mongodb-accounts.sh https://gist.github.com/coldfire84/93ae246f145ef09da682ee3a8e297ac8/raw/7b66fc4c4821703b85902c85b9e9a31dc875b066/mongodb-accounts.sh
sudo chmod +x mongodb-accounts.sh

sudo sed -i "s|<mongo-admin-user>|$MONGO_ADMIN|g" mongodb-accounts.sh
sudo sed -i "s|<mongo-admin-password>|$MONGO_PASSWORD|g" mongodb-accounts.sh
sudo sed -i "s|<web-app-user>|$WEB_USER|g" mongodb-accounts.sh
sudo sed -i "s|<web-app-password>|$WEB_PASSWORD|g" mongodb-accounts.sh
sudo sed -i "s|<mqtt-user>|$MQTT_USER|g" mongodb-accounts.sh
sudo sed -i "s|<mqtt-password>|$MQTT_PASSWORD|g" mongodb-accounts.sh

sudo docker create \
--name mongodb -p 27017:27017 \
--network nr-alexav3 \
-e MONGO_INITDB_ROOT_USERNAME=$MONGO_ADMIN \
-e MONGO_INITDB_ROOT_PASSWORD=$MONGO_PASSWORD \
-v /var/docker/mongodb/docker-entrypoint-initdb.d/:/docker-entrypoint-initdb.d/ \
-v /var/docker/mongodb/etc/:/etc/mongo/ \
-v /var/docker/mongodb/data/:/data/db/ \
-v /var/docker/backup:/backup/ \
--log-opt max-size=100m \
--log-opt max-file=5 \
mongo

sudo docker start mongodb
```

On first launch the init script should run, creating all of the required MongoDB users, as [outlined above.](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/blob/master/README.md#service-accounts)

The credentials defined under WEB_USER/ WEB_PASSWORD are your superuser account, required for setting up OAuth in the Web Service.

## Certificates
We will use the same SSL certificate to protect the NodeJS and MQTT services. Ensure that, before running these commands, your hosting solution has HTTPS connectivity enabled.

We'll use certbot to request a free certificate for the Web App, and its integration with CloudFlare.

First, install certbot:
```
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python3-certbot-dns-cloudflare
```

Create cloudflare.ini file under /home/username/.secrets/cloudflare.ini:
```
# Cloudflare API credentials used by Certbot
dns_cloudflare_email = <cloudflare email address>
dns_cloudflare_api_key = <cloudflare API key>
```
Request your certificates:
```
sudo certbot certonly \
--agree-tos \
--renew-by-default \
--dns-cloudflare \
--dns-cloudflare-credentials <path to cloudflare.ini> \
--dns-cloudflare-propagation-seconds 60 \
-d <fqdn of web API> \
--email <your email address>

sudo certbot certonly \
--agree-tos \
--renew-by-default \
--dns-cloudflare \
--dns-cloudflare-credentials <path to cloudflare.ini> \
--dns-cloudflare-propagation-seconds 60 \
-d <fqdn of MQTT> \
--email <your email address>
```
Renewals will be handled automatically by certbot, but we will need to configure a script to run on renewal that sends a SIGHUP to NGINX and a restart to mosquitto. We have to restart Mosquitto as it will not reload the TLS certificate on SIGHUP, see [here](https://github.com/eclipse/mosquitto/issues/524).
```
sudo vi /etc/letsencrypt/renewal-hooks/deploy/reload-containers.sh
```
Now paste the following contents into this script:
```
#!/bin/bash
docker kill --signal=HUP nginx
docker restart mosquitto
```
Finally, make this script executable:
```
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-containers.sh
```
## Mosquitto Container
A [custom mosquitto/ mosquitto-auth-plug container](https://hub.docker.com/r/coldfire84/mosquitto-auth/) is used in this deployment.
```
sudo mkdir -p /var/docker/mosquitto/config/conf.d
sudo mkdir -p /var/docker/mosquitto/data
sudo mkdir -p /var/docker/mosquitto/log
sudo chown -R 1883:1883 /var/docker/mosquitto/config
sudo chown -R 1883:1883 /var/docker/mosquitto/data
sudo chown -R 1883:1883 /var/docker/mosquitto/log

cd /var/docker/mosquitto/config
sudo wget -O mosquitto.conf https://gist.githubusercontent.com/coldfire84/9f497c131d80763f5bd8408762581fe6/raw/e656ca5ace3a4183dfa6f7bcbcb8acb9c16c0438/mosquitto.conf

cd /var/docker/mosquitto/config/conf.d/
sudo wget -O node-red-alexa-smart-home-v3.conf https://gist.github.com/coldfire84/51eb34808e2066f866e6cc26fe481fc0/raw/88b69fd7392612d4be968501747c138e54391fe4/node-red-alexa-smart-home-v3.conf

export MQTT_DNS_HOSTNAME=<IP/ hostname used for SSL Certs>
export MONGO_SERVER=<mongodb container name>
export MQTT_USER=<username>
export MQTT_PASSWORD=<password>

sudo sed -i "s/<mongo-server>/$MONGO_SERVER/g" node-red-alexa-smart-home-v3.conf
sudo sed -i "s/<user>/$MQTT_USER/g" node-red-alexa-smart-home-v3.conf
sudo sed -i "s/<password>/$MQTT_PASSWORD/g" node-red-alexa-smart-home-v3.conf
sudo sed -i "s/<dns-hostname>/$MQTT_DNS_HOSTNAME/g" node-red-alexa-smart-home-v3.conf
sudo sed -i "s|/usr/local/src|/usr/local/lib|g" node-red-alexa-smart-home-v3.conf

```
Then start the container:
```
sudo docker create --name mosquitto \
--network nr-alexav3 \
-p 1883:1883 \
-p 8883:8883 \
-v /etc/letsencrypt:/etc/letsencrypt \
-v /var/docker/mosquitto/config:/mosquitto/config \
-v /var/docker/mosquitto/data:/mosquitto/data \
-v /var/docker/mosquitto/log:/mosquitto/log \
--restart=always \
--log-opt max-size=10m \
--log-opt max-file=5 \
coldfire84/mosquitto-auth:development
```
## Redis Container
Redis server container is used by express-limiter.
```
sudo mkdir -p /var/docker/redis/data
sudo docker create --name redis \
--network nr-alexav3 \
-v /var/docker/redis/data:/data \
--restart always \
--log-opt max-size=10m \
--log-opt max-file=5 \
redis
```

## NodeJS WebApp Container
A [customer container](https://hub.docker.com/r/coldfire84/nr-alexav3-web/) is created used for the NodeJS Web API.

Pull/ start the container:
```
export WEB_HOSTNAME=<fqdn of web service>
export MQTT_URL=mqtt://<mqtt docker container name>
export MQTT_USER=<username>
export MQTT_PORT=<port>
export MQTT_PASSWORD=<password>
export MONGO_HOST=<mongodb docker container name>
export MONGO_PORT=<port>
export WEB_USER=<username>
export WEB_PASSWORD=<password>
export MAIL_SERVER=<hostname/IP>
export MAIL_USER=<username>
export MAIL_PASSWORD=<password>
export GOOGLE_ANALYTICS_TID=<Google Analytics ID, i.e. UA-XXXXXXXXX)
export COOKIE_SECRET=<secret used for HTTPS cookies>
export ALEXA_CLIENTID=<skill send events client id>
export ALEXA_CLIENTSECRET=<skill send events client secret>
export HOMEGRAPH_APIKEY=<Google Home Graph API Key>
export GHOMEJWT='<JSON JWT for Home Graph API>'

sudo docker create \
--name nr-alexav3-web \
--network nr-alexav3 \
-p 3000:3000 \
-v /etc/letsencrypt:/etc/letsencrypt \
-v /var/docker/red/credentials:/root/.aws/credentials \
-e ALEXA_DEBUG=true \
-e WEB_HOSTNAME=$WEB_HOSTNAME \
-e MQTT_URL=$MQTT_URL \
-e MQTT_PORT=$MQTT_PORT \
-e MQTT_USER=$MQTT_USER \
-e MQTT_PASSWORD=$MQTT_PASSWORD \
-e MONGO_HOST=$MONGO_HOST \
-e MONGO_PORT=$MONGO_PORT \
-e MONGO_USER=$WEB_USER \
-e MONGO_PASSWORD=$WEB_PASSWORD \
-e MAIL_SERVER=$MAIL_SERVER \
-e MAIL_USER=$MAIL_USER \
-e MAIL_PASSWORD=$MAIL_PASSWORD \
-e GOOGLE_ANALYTICS_TID=$GOOGLE_ANALYTICS_TID \
-e COOKIE_SECRET=$COOKIE_SECRET \
-e ALEXA_CLIENTID=$ALEXA_CLIENTID \
-e ALEXA_CLIENTSECRET=$ALEXA_CLIENTSECRET \
-e HOMEGRAPH_APIKEY=$HOMEGRAPH_APIKEY \
-e "GHOMEJWT=$GHOMEJWT" \
--restart always \
--log-opt max-size=100m \
--log-opt max-file=5 \
coldfire84/nr-alexav3-web:development
```
Note it is assumed this web-app will be reverse proxied, i.e. HTTPS (NGINX) ---> 3000 (NodeJS)

| Env Variable | Purpose |
|--|--|
|MONGO_HOST|Mongodb Hostname/ IP that contains "users" db|
|MONGO_PORT|Mongodb port|
|MONGO_USER|User to connect to mongodb as|
|MONGO_PASSWORD|Password to connect to mongodb with|
|MQTT_URL|Mqtt server hostname/ ip address|
|MQTT_USER|User to connect to MQTT as|
|MQTT_PASSWORD|Password to connect to MQTT with|
|MAIL_SERVER|Mail server for sending out lost password/ reset emails|
|MAIL_USER|Mail server user account|
|MAIL_PASSWORD|Mail Server password|

### Build from Source
For the **latest** code (there could be stability issues) you can build your container from source using these commands:
```
cd ~
rm -rf nodejs-webapp
mkdir nodejs-webapp
cd nodejs-webapp/
git clone --single-branch -b development https://github.com/coldfire84/node-red-alexa-home-skill-v3-web.git .
sudo docker build -t red:0.10 -f Dockerfile .
```
Then, when you use the [commands](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/wiki/Deploy-Your-Own#nodejs-webapp-container) to create/ run your container replace the last line:
```
coldfire84/nr-alexav3-web:development
```
with this:
```
red:0.10
```

## Nginx 

```
sudo mkdir -p /var/docker/nginx/conf.d
sudo mkdir -p /var/docker/nginx/stream_conf.d
sudo mkdir -p /var/docker/nginx/includes
sudo mkdir -p /var/docker/nginx/www

export WEB_HOSTNAME=<external FQDN of web app>
export MQTT_DNS_HOSTNAME=<external FDQN of MQTT service>

# Get Config Files
sudo wget -O /var/docker/nginx/conf.d/default.conf https://gist.github.com/coldfire84/47f90bb19a91f218717e0b7632040970/raw/65bb04af575ab637fa279faef03444f2525793db/default.conf

sudo wget -O /var/docker/nginx/includes/header.conf https://gist.github.com/coldfire84/47f90bb19a91f218717e0b7632040970/raw/65bb04af575ab637fa279faef03444f2525793db/header.conf

sudo wget -O /var/docker/nginx/includes/letsencrypt.conf https://gist.github.com/coldfire84/47f90bb19a91f218717e0b7632040970/raw/65bb04af575ab637fa279faef03444f2525793db/letsencrypt.conf

sudo wget -O /var/docker/nginx/conf.d/nr-alexav3.cb-net.co.uk.conf https://gist.github.com/coldfire84/47f90bb19a91f218717e0b7632040970/raw/c234985e379a08c7836282b7efaff8669368dc41/nr-alexav3.cb-net.co.uk.conf

sudo wget -O /var/docker/nginx/includes/restrictions.conf https://gist.github.com/coldfire84/47f90bb19a91f218717e0b7632040970/raw/65bb04af575ab637fa279faef03444f2525793db/restrictions.conf

sudo wget -O /var/docker/nginx/includes/ssl-params.conf https://gist.github.com/coldfire84/47f90bb19a91f218717e0b7632040970/raw/65bb04af575ab637fa279faef03444f2525793db/ssl-params.conf

sudo wget -O /var/docker/nginx/conf.d/mq-alexav3.cb-net.co.uk.conf https://gist.github.com/coldfire84/47f90bb19a91f218717e0b7632040970/raw/c234985e379a08c7836282b7efaff8669368dc41/mq-alexav3.cb-net.co.uk.conf

sudo sed -i "s/<web-dns-name>/$WEB_HOSTNAME/g" /var/docker/nginx/conf.d/nr-alexav3.cb-net.co.uk.conf
sudo sed -i "s/<web-dns-name>/$WEB_HOSTNAME/g" /var/docker/nginx/conf.d/mq-alexav3.cb-net.co.uk.conf
sudo sed -i "s/<mq-dns-name>/$MQTT_DNS_HOSTNAME/g" /var/docker/nginx/conf.d/mq-alexav3.cb-net.co.uk.conf

if [ ! -f /etc/letsencrypt/dhparams.pem ]; then
    sudo openssl dhparam -out /etc/letsencrypt/dhparams.pem 2048
fi

sudo docker create --network nr-alexav3 --name nginx -p 80:80 -p 443:443 \
-v /var/docker/nginx/conf.d/:/etc/nginx/conf.d/ \
-v /var/docker/nginx/stream_conf.d/:/etc/nginx/stream_conf.d/ \
-v /etc/letsencrypt:/etc/nginx/ssl/ \
-v /var/docker/nginx/includes:/etc/nginx/includes/ \
-v /var/docker/nginx/www/:/var/www \
--restart always \
--log-opt max-size=100m \
--log-opt max-file=5 \
nginx
```
## Dynamic DNS
Depending on how/ where you deploy you may suffer from "ephemeral" IP addresses (i.e. on Google Cloud Platform). You can pay for a Static IP address, or use ddclient to update CloudFlare or similar services.

```
mkdir -p /var/docker/ddclient/config

docker create \
--name=ddclient \
-v /var/docker/ddclient/config:/config \
linuxserver/ddclient

sudo vi /var/docker/ddclient/config/ddclient.conf

##
## Cloudflare (cloudflare.com)
##
daemon=300
verbose=yes
debug=yes
use=web, web=ipinfo.io/ip
ssl=yes
protocol=cloudflare
login=<cloudflare username>
password=<cloudflare global API key>
zone=<DNS zone>
<FQDN of web service>, <FQDN of MQTT service>
```

## Create and Configure Lambda Function
Create a new AWS Lambda function in **both**:
* eu-west-1
* us-east-1

Upload [node-red-alexa-home-skill-v3-lambda.zip](https://github.com/coldfire84/node-red-alexa-home-skill-v3-lambda/blob/development/node-red-alexa-home-skill-v3-lambda.zip) from the [node-red-alexa-home-skill-v3-lambda](https://github.com/coldfire84/node-red-alexa-home-skill-v3-lambda) repo.

Set options as below:
* **Runtime**: Node.js 10.x
* **Handler**: index.handler

From the top right of the Lambda console, copy the "ARN", i.e. arn:aws:lambda:eu-west-1:`<number>`:function:node-red-alexa-smart-home-v3-lambda - you will need this for the Alexa skill definition.

Finally, define an environment variable:
```
WEB_API_HOSTNAME : set this to your web API hostname, i.e. "nr-alexav3.cb-net.co.uk"
```
## Create and Configure the Alexa Skill
Under Build | Account Linking:
* Authorization URI: https://`<hostname>`/auth/start
* Access Token URI: https://`<hostname>`/auth/exchange
* Client ID: is generated by system automatically on creating a new service via https://`<hostname>`/admin/services (client id starts at 1, is auto incremented)
* Gather redirect URLs from ALexa Skill config, enter with comma separation, i.e.
* Client Secret: manually generated numerical (yes, *numerical only*) i.e. 6600218816767991872626
* Client Authentication Scheme: Credentials in request body
* Scopes: access_devices and create_devices
* Domain List: `<hostname used to publish web service>`

Under Build | Permissions:
* Enable Send Alexa Events
* Make note of the Alexa Client Id and Alexa Client Secret

Use the Client Id/ Client Secret in the ENV variables, defined when you create the Docker Container:
```
export ALEXA_CLIENTID=<skill send events client id>
export ALEXA_CLIENTSECRET=<skill send events client secret>
```


## Configure Web Service OAuth
* Browse to https://`<hostname>` and login to the Web Service using the [credentials supplied in launching the Web App container via MQTT_USER and MQTT_PASSWORD](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/blob/master/README.md#nodejs-webapp-container)
* Browse to https://`<hostname>`/admin/services, create a new service using the same numerical secret above

Domain list is comma separated, for example: `layla.amazon.com,pitangui.amazon.com,alexa.amazon.co.jp`


![OAuth Service definition](https://github.com/coldfire84/node-red-alexa-home-skill-v3-web/blob/master/static/images/oAuthSvc.png "Exmple OAuth Service")

## Firewall Configuration
Decide where you'll host this web service, you'll need to open:
* Internet > TCP port 443 : HTTPS
* Internet > TCP port 8883 : MQTTS

The following commands will configure UFW and Docker:
```
sudo apt-get install ufw

# Set Default Rules
sudo ufw default allow outgoing
sudo ufw default deny incoming
# Allow Management
sudo ufw allow 22
# Allow HTTP/HTTPS, we auto-rediect from HTTP>HTTPS
sudo ufw allow 443
sudo ufw allow 80
sudo ufw allow 8883
# Allow internal Docker network traffic for Redis, MQTT, MongoDB and NodeJS
sudo ufw allow from 172.18.0.0/16 to any port 3000 proto tcp
sudo ufw allow from 172.18.0.0/16 to any port 1883 proto tcp
sudo ufw allow from 172.18.0.0/16 to any port 27017 proto tcp
sudo ufw allow from 172.18.0.0/16 to any port 6397 proto tcp

# Ensure Docker/ UFW inter-op (without this UFW rules are bypassed)
sudo echo "{
\"iptables\": false
}" > /etc/docker/daemon.json
sudo sed -i -e 's/DEFAULT_FORWARD_POLICY="DROP"/DEFAULT_FORWARD_POLICY="ACCEPT"/g' /etc/default/ufw
sudo ufw reload
# Use ifconfig/ sudo docker networks ls to find the network id, it will start "br-"
sudo iptables -t nat -A POSTROUTING ! -o br-<network id> -s 172.18.0.0/16 -j MASQUERADE
sudo apt-get install iptables-persistent netfilter-persistent
# Save existing rules!
sudo docker restart
```
Additionally you can configure fail2ban to provide brute-force protection on your server following the [instructions here.](https://www.linode.com/docs/security/using-fail2ban-for-security/)

## Configure Cloudwatch Logs
### Create a Identity/ Group
From the AWS IAM console:
* Add a user: node-red-logger
* Add a group: grp-node-red-log
* Assign 'AmazonAPIGatewayPushToCloudWatchLogs' managed policy to the group.

### Generate and Save API Key/ Secret
Create a file that you can pass-through to docker container as ```/root/.aws/credentials``` - I use ```/var/docker/red/credentials``` in the command-line example for the container.

This file should contain:
```
[default]
aws_access_key_id = <YOUR_ACCESS_KEY_ID>
aws_secret_access_key = <YOUR_SECRET_ACCESS_KEY>
```

## Mongodb Backups
Everything else is immutable, so our only real concern here is Mongodb backups.

1. Create a new S3 bucket, i.e: s3-node-red-alexa (capture access token and secret access token)
2. Create a new AWS Identity to use for access to the s3 bucket, i.e: id-backup-node-red-alexa, ensure you capture the access and secret access key.
3. Create a new Policy and attach to the new identity:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:ListBucket",
                "s3:PutObjectAcl"
            ],
            "Resource": "arn:aws:s3:::<s3-bucket-name>/*"
        }
    ]
}
```
4. Install aws cli on the host using the command: ```sudo snap install aws-cli --classic```
5. Configure aws cli using the command: ```aws configure``` entering the access and secret access key
6. Create a new script under: ~/scripts/s3-backup-mongodb.sh
```
#!/bin/bash

# Variables
########################### 
CONTAINER="mongodb"
DATETIME=$(date +"%Y_%m_%d")
BACKUP_PATH="/var/docker/backup"
LOCAL_BACKUP_THRESHOD="7"
DROPBOX_BACKUP_THRESHOLD="28"
# Container paths to backup

# Script
########################### 
echo "Backing up conatiner: $CONTAINER"
echo "Using backup path for tgz storage: $BACKUP_PATH"
echo "Local backup threshold: $LOCAL_BACKUP_THRESHOD"
echo "Remote backup threshold: $DROPBOX_BACKUP_THRESHOLD"

# Perform Container Backup to tgz

# Perform Backup
CONTAINER_UPPER=$(echo $CONTAINER | awk '{print toupper($0)}')
PATH_REPLACE=$(echo $i | sed -e 's/\//-/g')
FILENAME="$DATETIME-$CONTAINER_UPPER$PATH_REPLACE.tgz"

# Use mongodump to backup database
mkdir -p /var/docker/backup/$CONTAINER_$DATETIME
docker exec -e CONTAINER=$CONTAINER -e DATETIME=$DATETIME -it mongodb mongodump --host $CONTAINER:27017 --username <username> --authenticationDatabase admin --password <password> --out /backup/$CONTAINER_$DATETIME
# Archive backup
tar -cvzf /var/docker/backup/$FILENAME /var/docker/backup/$CONTAINER_$DATETIME
# Remove backup files
echo "Will remove folder: /var/docker/backup/$CONTAINER_$DATETIME/"
rm -rf /var/docker/backup/$CONTAINER_$DATETIME/

# Check for backup in expected backup path
BACKUP_FILE="$BACKUP_PATH/$FILENAME"
if [[ ! -f $BACKUP_FILE ]]; then
    echo "ERROR Backup file NOT found: $BACKUP_PATH/$FILENAME"
    exit 1;
else
    echo "SUCCESS Backup file found: $BACKUP_PATH/$FILENAME"
fi

# Upload Backup to AWS S3
aws s3 cp $BACKUP_PATH/$FILENAME s3://<s3-bucket-name>/$FILENAME

# Cleanup LOCAL backup files older than Now - $LOCAL_BACKUP_THRESHOD days
THRESHOLD=$(date +"%Y_%m_%d" -d "-$LOCAL_BACKUP_THRESHOD days");
for i in $BACKUP_PATH/*$PATH_REPLACE.tgz
do
    IFS='/' read -ra arrfilepath <<< "$i";
    IFS='-' read -ra arrfilename <<< "${arrfilepath[-1]}";
    if [[ ${arrfilename[0]} < $THRESHOLD ]]; then
        rm $i;
        echo "INFO Deleted aged backup: $i"
    fi
done
```
6. Edit root crontab using the command ```sudo crontab -e```, adding the following line (this will trigger a weekly backup at 22:45 every Saturday):
```
45 22 * * 6 /bin/bash <path to script>/s3-backup-mongodb.sh > <path to script>/backup-mongodb.log
```