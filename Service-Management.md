## Backup of MongoDB
MongoDB stores usernames, oauth keys, device definitions, user MQTT topics etc. 

Every other component is throw-away and can be recreated as above.

```
sudo mkdir -p /var/docker/dropbox-uploader
Browse to: https://www.dropbox.com/developers/apps and create an application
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

## Performing a MongoDB Restore
* Create MongoDB Docker container
* Ensure that NodeJS web-app, Mosquitto Docker containers are not running 
* Copy tgz file to new host, extract into a folder under /var/docker/backup
* Start the MongoDB Docker container

Execute the command below to restore the database to this new Docker container:

```
mongorestore --host localhost --port 27017 --username <admin username> --password <password> /backup/<backup folder name>
```
Once restored, you can now restart MongoDB Docker container, followed by the Mosquitto and NodeJS Docker containers.

## Renewing LetsEncrypt Certificates
The commands are added to a crontab script and must be executed every 3 months at **the latest**.
```
sudo vi ~/scripts/cert-renew.sh
```

Paste the code below into the script, changing instances of \<FQDN of web app\>, \<FQDN of MQTT instance\>, \<username\> and \<email address\>:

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
```

## MQTT
Test MQTT events are being received for a specific user:
```
mosquitto_sub -h <mqtt-server> --username '<username>' --pw '<password>' -t command/<username>/# -i test_client
```

## Databases
### Cleanup OAUTH2 Access Tokens
This is **automated** using a [MongoDB TTL index](https://docs.mongodb.com/manual/tutorial/expire-data/#expire-data-from-collections-by-setting-ttl).
```
db.accesstokens.createIndex( { "expires": 1 }, { expireAfterSeconds: 0 } )
db.alexaauthaccesstokens.createIndex( { "expires": 1 }, { expireAfterSeconds: 0 } )
```
#### Manual Cleanup
To manually remove access tokens follow the stpes below
```
db.accesstokens.deleteMany({
	"expires" : {
		$lt: new Date(new Date().setDate(new Date().getDate()-1))
	}
})
```
Filter for a specific user:
```
db.accesstokens.count({
	"user" : ObjectId("<_id>"),
	"expires" : {
		$lt: new Date(new Date().setDate(new Date().getDate()-1))
	}
})
```
### Remove a Database
```
mongod
show dbs
use users
db.dropDatabase()
```

### View Collections
```
mongod
show dbs
use users
show collections
```

### Change MongoDB User Password
```
db.changeUserPassword("<username>", "<new password>")
```
### Remove MongoDB User
```
use admin
db.dropUser("mqtt-user")
```

### Reset Users OAuth
```
db.grantcodes.find({user: ObjectId("<id>"), application: ObjectId("<id>") })
db.grantcodes.deleteOne({user: ObjectId("<id>"), application: ObjectId("<id>") })

db.refreshtokens.find({user: ObjectId("<id>"), application: ObjectId("<id>") })
db.refreshtokens.deletOne({user: ObjectId("<id>"), application: ObjectId("<id>")})

db.accesstokens.find({user: ObjectId("<id>"), application: ObjectId("<id>")})
db.accesstokens.deleteMany({user: ObjectId("<id>"), application: ObjectId("<id>")})
```
### Extend MQTT Topics

```
// Update a testaccount of your choice (find and replace 'testaccount' in ALL of the commands below)
db.accounts.find( { username:'testaccount'} ).forEach(function(doc) {    
    var newTopic = "message/" + doc.username + "/#/";
    db.topics.update( { _id: doc.topics }, { $push: { topics: newTopic } } );
})

// Check 'testaccount' topic look OK
db.topics.find()

// Apply the topics changes to *ALL* accounts (find and replace 'testaccount' with your actual test account)
db.accounts.find({ username:{$not:/testaccount/}}).forEach(function(doc) {
	var newTopic = "message/" + doc.username + "/#/";
    db.topics.update( { _id: doc.topics }, { $push: { topics: newTopic } } );
})
```
