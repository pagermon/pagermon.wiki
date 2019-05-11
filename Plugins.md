# Notification

## Discord Notifications

To get Discord Notifications working with Pagermon you need a few things
* Create a new account or have Admin Access on a Discord Server
* Get Discord Webhooks

### **Discord Account**

To create a Discord account you will need to download Discord App on your PC OS (Linux,OSX or Windows) or create an account on the Discord Website ([Register Account](https://discordapp.com/register))

Once you have registered you can create a Discord Server see link - [Create Server](https://support.discordapp.com/hc/en-us/articles/204849977-How-do-I-create-a-server-)

### **Discord Webhooks**

The Discord Webhoo will allow communication between Pagermon and Discord Channel and this Webhook goes into the Discord Plugin under each Alias you want to send to discord

To get Discord Webhook see link - [Create Webhook](https://support.discordapp.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

Once you have the Webhook you can put this in the Pagermon Discord Plugin under each Alias you want to send to Discord Server.

## Filter Plugin

This is how to Filter incoming messages based on regex

## Gotify Notifications

This is how to get Gotify Notifications

## MessageRepeat Plugin

This is how to use the MessagerRepeatPlugin

## MicrosoftTeams Notifications

This is how to get Microsoft Teams Notifications

## Pushover Notifications

To get Pushover Notifications working with Pagermon you need a few things
* Pushover Account
* Pushover Bot API Key

### **Pushover Account**

Get an account from [Pushover.net](https://pushover.net/)

### **Pushover API Key**

Get Api from https://pushover.net/

## RegexReplace Plugin

This is how to use the RegexReplace Plugin

## SMTP Notifications

This is how to get SMTP (Mail) Notifications

### **SMTP Setup**

1) Click **Enable the SMTP Plugin** under settings
2) Enter the following details below:     
**Mail From Address:** This is the address you want to see in the FROM email address eg. pagermon@mydomainame.com            
**Mail From Name:** This is the name you want associated with the FROM email address eg. Pagermon Server    
**Hostname:** This is the hostname/ip of your mail server eg. mail.mydomainame.com   
**Port:** This is the port for the mail server eg. 25 or 465 (SSL)   
**SMTP Username:** This is the Username use to authenticate to your mail server   
**SMTP Password:** This is the Password to authenticate to your mail server   
**Enable Enable SSL/TLS** Tick this if you want to use SSL/TSL (Secure Authentication)   

### **SMTP Use**
Click the **SMTP Plugin** checkbox under each alias you want to have SMTP (Mail) notifications to be sent.

## Slack Notifications

This is how to get Slack Notifications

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

If you want to transmit Pagermon messages to a certain user there is a few way you can do this

**From your Telegram app:**

1) Start a new chat with **userinfobot**
2) Start the bot `/start`
3) The bot give a human readable answer with your Id, First and Last name.

**Or**

1) Start a new chat with **jsondumpbot**
2) Start the bot `/start`
3) The bot give a machine readable answer in **json** format. Your id is `from.id` or `chat.id`

**From your web browser:**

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

## Template Plugin

This is how to use the Template Plugin

## Twitter Notifications

This is how to get Twitter Notificaitons

## Shell Script Plugin

### **Script Setup**

The Shell plugin allows you to run your own scripts (bash / powershell) for the desired aliases.
- Enable the plugin in "Settings" 
- Create or edit the desired alias
 - Enable shell plugin for this alias and create file named {ID}.sh (Linux) or {ID}.ps1 (Windows)
**Files must be stored into "pagermon/server/plugins/Shell/"**
**Ex :** "5.sh", 5 represents the alias ID
 - To use the same script file as another alias, enter the alias ID of the file to be used in the "Override Alias" field

### **Script Use**
 
The script receives 3 arguments, <address (Integer)> <message (Text)> <data (JSON)>
 Data contains many elements like, Id, timestamp, alias, agency, icon, color,  pluginconf...
