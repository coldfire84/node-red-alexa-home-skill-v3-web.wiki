## Backup of MongoDB
MongoDB stores usernames, oauth keys, device definitions, user MQTT topics etc. 

Every other component is throw-away and can be recreated as above.

```
sudo mkdir -p /var/docker/dropbox-uploader
Browse to: https://www.dropbox.com/developers/apps/info/g862o2ksqwcijuz
Generate API key

docker run -it --rm -v /var/docker/dropbox-uploader:/config peez/dropbox-uploader

mkdir ~/scripts/
cd ~/scripts

wget -O backup-mongodb.sh https://gist.github.com/coldfire84/81c3239c9fb477d64a166418f209871d/raw/d7c9d94403dc62d818886a8e42b616331a792103/backup-mongodb.sh

export MONGO_ADMIN=<username>
export MONGO_PASSWORD=<password>
sudo sed -i "s/<mongo-admin>/$MONGO_ADMIN/g" ~/scripts/backup-mongodb.sh
sudo sed -i "s/<password>/$MONGO_PASSWORD/g" ~/scripts/backup-mongodb.sh

sudo crontab -e

# Add
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games
SHELL=/bin/bash
00 23 * * * /home/<username>/scripts/backup-mongodb.sh > /home/<username>/scripts/backup-mongodb.log
```

## Renewing LetsEncrypt Certificates
The commands are added to a crontab script and must be executed every 3 months at **the latest**.
```
sudo vi ~/scripts/cert-renew.sh
```

Paste the code below into the script, changing instances of <FQDN of web app>, <FQDN of MQTT instance>, <username> and  <email address>:

```
#!/bin/bash

docker run -it --rm --name letsencrypt \
-v "/var/docker/ssl:/etc/letsencrypt" \
--volumes-from nginx certbot/certbot certonly \
--webroot \
--webroot-path /var/www \
--agree-tos \
--renew-by-default \
-d <FQDN of web app> \
--email <email address>
 
docker run -it --rm --name letsencrypt \
-v "/var/docker/ssl:/etc/letsencrypt" \
--volumes-from nginx certbot/certbot certonly \
--webroot \
--webroot-path /var/www \
--agree-tos \
--renew-by-default \
-d <FQDN of MQTT instance> \
--email <email address>

sudo crontab -e
0 1 1 * * /home/<username>/scripts/cert-renew.sh > /home/<username>/scripts/cert-renew.log 