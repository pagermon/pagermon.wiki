# Home

This is the Wiki for the [Pagermon](https://github.com/davidmckenzie/pagermon) Project developed by [David](https://github.com/davidmckenzie)

PagerMon is an API driven client/server framework for parsing and displaying pager messages from multimon-ng.

It is built around POCSAG messages, but should easily support other message types as required.

The UI is built around a Node/Express/Angular/Bootstrap stack, while the client scripts are Node scripts that receive piped input.

## Features

* Capcode aliasing with colors and [FontAwesome](https://fontawesome.io/icons/) icons
* API driven extensible architecture
* Single user, multiple API keys
* SQLite database backing
* Configurable via UI
* Pagination and searching
* Filtering by capcode or agency
* Duplicate message filtering
* Keyword highlighting
* WebSockets support - messages are delivered to clients in near realtime
* Pretty HTML5
* Native browner notifications
* Push notifications
    * [Pushover](https://pushover.net/) Integration - near realtime muti-device notification service
    * [Telegram](https://telegram.org/) Integration - near realtime cloud based multi-device messaging
    * Email Support for conventional SMTP email notifications 
* May or may not contain cute puppies

### Planned Features

* Multi-user support
* Other database support (MongoDB and DynamoDB planned)
* Horizontal scaling
* Enhanced message filtering
* Bootstrap 4 + Angular 2 support
* Enhanced alias control
* Graphing
* Non-sucky documentation

### Screenshots

![main view](http://i.imgur.com/QWKoJjb.jpeg)

![desktop view](http://i.imgur.com/Zik74Dl.jpeg)

![alias edit](http://i.imgur.com/gus8QTe.jpeg)


# Getting Started

These instructions will help you get Pagermon up and running on your local machine for development and testing purposes.

Pagermon comes in two parts
* Server - Serves Web Content and receives pager info from client. 
* Client - Decodes Pager Information and sends it to client.

# Server Installation

## Prerequisites

These programs/libraries are required for Pagermon Server to work

* [nodejs](https://nodejs.org/) - JavaScript Programming Language
* [npm](https://www.npmjs.com/) - Javascript Package Manager
* [PM2](http://pm2.keymetrics.io/) - Advanced Node.js Process Manager
* [sqlite3](www.sqlite.org) - Flat File Database Engine
* [Git Client](https://git-scm.com/) - Github.com client for getting source code
* Terminal Editor eg. Nano or Vi

### Recommended

* [nvm](https://github.com/creationix/nvm#installation) - Node Version Manager
* [nginx](https://www.nginx.com/)/[Apache](https://httpd.apache.org/) or some kind of reverse proxy for SSL offloading

## Installing Prerequisites

1) Run the following commands from Terminal:
``` 
    sudo apt-get install npm sqlite3 nodejs git nano vi
    npm install npm@latest -g
    npm install pm2@latest -g
```

## Installing Pagermon Server

1) Clone the Pagermon repo from https://github.com/davidmckenzie/pagermon
```
git clone https://github.com/davidmckenzie/pagermon.git
```
2) Move into the Pagermon directory
```
cd pagermon/
```
3) Copy process-default.json to process.json
```
cp server/process-default.json server/process.json
````
4) Use your fave editor to edit process.json to suit your environment
```
vi process.json` or `nano process.json
```
5) Move into Pagermon Server directory
```
cd server
```
6) Install required node libraries
```
npm install
```
7) Set node enviroment to production
```
export NODE_ENV=production
```

# Running Pagermon 

So Pagermon can run 2 ways:

* Stand Alone - Run manually using node
This will run the program and output logs to screen(console) -  (mostly for development)
* PM2 - Run Automatically sing Pm2. 
This will also restart Pagermon instance if it crashes - (mostly for production)


## Stand Alone

Type the following into the Terminal:
```
node app.js
```

Pagermon will now run and output access and error logs to console screen

## PM2

1) Type the following into the Terminal:
```
pm2 start process.json
```

2) To start on boot, let pm2 handle it:
```
    sudo pm2 startup
    pm2 save
```
3) You probably want to rotate logs, too:
```
    $ pm2 install pm2-logrotate
    $ sudo pm2 logrotate -u user
```

# Accessing Pagermon

1) Now login via the website, default port is 3000, default credentials are 'admin' / 'changeme'
2) Head to /admin, change your password, and generate some API keys
3) Grab your API keys and drop them in the PagerMon client, then you're good to go!

# Client Installation

## Installing Pagermon Client


# Notifications

## Telegram Notifications

To get Telegram Notifications working with Pagermon you need a few things
* Telegram Account/App
* Telegram Bot API Key
* Telegram Channel/Group or User Chat ID

### **Telegram Account**
1) Download Telegram on your mobile device from [Telegram App](https://telegram.org/apps) Page
2) Open the App and enter your phone number and enter confirmation code

### **Telegram Bot API Key**

This is the key that will allow communication between Pagermon and Telegram API and goes into Settings in Pagermon

1) Click Contacts at the bottom of the screen 
2) In the search bar at the top of the screen enter @BotFather and click on it
3) Click Start to start conversation with BotFather
4) Type /newbots or click on /newbots from the list of commands
5) Enter the name you wish to call your Bot eg. PagermonBot or Pagermon_Bot
6) Enter the username you want for your bot. Just enter the same as above.
7) Write/Copy down the HTTP API that is given as this is the Telegram API Key you need.
It will look like this: `517933208:Z1AcweYqmPgatZ4BARcwKxDCdOHByP13GOq`
8) Enter this HTTP API into the Settings section in Pagermon.

### **Telegram Channel/Group/User Chat ID**
This is the Chat ID of the channel/group or User that goes into each Alias in Pagermon
Select below which one you want to send Pagermon notifications to.

**Channel/Group:**

If you want to transmit Pagermon messages into a Telegram Channel/Group
1) Create a channel/group in the Telegram App
2) Add your bot to your channel/group as **ADMIN** otherwise it won't be able to talk in the channel/group
3) To get the Chat ID Right Click [Here](https://api.telegram.org/botINSERTAPIKEYHERE/getUpdates) and open in a new window
4) Edit address and after `https://api.telegram.org/bot` insert the API Key for your bot so it looks like this
`https://api.telegram.org/bot517933208:Z1AcweYqmPgatZ4BARcwKxDCdOHByP13GOq/getUpdates` and hit enter..
5) Go to the channel/group on your device and type some text and hit enter
6) Refresh the getupdates page `https://api.telegram.org/bot517933208:Z1AcweYqmPgatZ4BARcwKxDCdOHByP13GOq/getUpdates` and your should see JSON data on there.
Example: `{"ok":true,"result":[{"update_id":39566311,
"channel_post":{"message_id":3,"chat":{"id":-2083877824678,"title":"Your Channel/Group Name","type":"channel or group"},"date":1541396850,"text":"Hi To Channel/Group"}}]}`
7) get the data after "id": which will be usually start with a minus sign - eg. `-2083877824678`
8) Enter this Chat ID into Telegram section in the Alias in Pagermon

**User:**

If you want to transmit Pagermon messages to a certain user.
1) Lookup user bot username in search bar and start conversation with bot
2) To get the Chat ID Right Click [Here](https://api.telegram.org/botINSERTAPIKEYHERE/getUpdates) and open in a new window
4) Edit address and after https://api.telegram.org/bot insert the API Key for your bot so it looks like this
`https://api.telegram.org/bot517933208:Z1AcweYqmPgatZ4BARcwKxDCdOHByP13GOq/getUpdates` and hit enter..
5) Send a txt message to your bot in Telegram.
6) Refresh the getupdates page `https://api.telegram.org/bot517933208:Z1AcweYqmPgatZ4BARcwKxDCdOHByP13GOq/getUpdates` and your should see JSON data on there.
Example: `{"ok":true,"result":[{"update_id":39566311,
"message":{"message_id":3,"from":{"id":483981256,"is_bot":false,"first_name":"FIRSTNAME","last_name":"LASTNAME","username":"USERNAME","language_code":"en-GB"},"chat":{"id":847257031,"first_name":"FIRSTNAME","last_name":"LASTNAME","username":"USERNAME","type":"private"},"date":1541396850,"text":"Hello Bot"}}]}`
7) get the data after "id": which will look like `483981256`
8) Enter this Chat ID into Telegram section in the Alias in Pagermon


