**All these commands start with "!filter" or "!automod" in place of +**

* **+ info** [DMs only] (optionally add "e" or "explicit" with permission to warn to see explicit info)  
DMs information about the auto filter

**All commands below require administrator permission**  
* **+ addbadword**  
Usage: + addbadword word, (optionable)euphemism, (optional)size of warning

* **+ togglecontainword** 
Usage: + togglecontainword word  
Toggles if the word will result in an infraction when it's inside of another word

* **+ removebadword**  
Usage: !removebadword word

* **+ channeltoggle**
Toggles auto-mod in that channel

* **+ addignoredrole**  
Usage: + addignoredrole (mention role or paste role ID here)  
Makes the role unable to be warned

* **+ removeignoredrole**
Usage: + removeignoredrole (mention role or paste role ID here)  
Makes the role unable to be warned able to be warned

* **+ toggleinvitewarn**  
Toggles being warned for posting discord invites

* **+ addallowedlink**
Usage: + addallowedlink (link like "youtube.com")
Adds link to whitelist of allowed links

* **+ removeallowedlink**
Usage: + removeallowedlink (link like "google.com")
Removes link from whitelist and disables whitelist if only link

* **+ addallowedlinkrole** 
Usage: + addallowedlinkrole (role name or ID)
Makes role ignore link filtering

* **+ removeallowedlinkrole** 
Usage: + removeallowedlinkrole (role name or ID)
Makes role that ignored link filtering now subject to it

* **+ togglenamefilter**
Toggle moderation of usernames using the same bad word system as messages           
**Note**: Setting of a backup channel using "!logs setbackupchannel" in a channel everyone can see is recommended in case of users with closed DMs 

* **+ setmaxnewlines**  
Usage: + removeallowedlinkrole (number to specify maximum, or negative number or "null" or "none" to disable)  
Sets maximum amount of "new lines" allowed in a message  

* **+ whitelistguild**
Usage: + whitelistguild (Server ID)
Adds server to whitelist so that invites leading to that server won't be filtered  
**Note** Your server is not currently included by default. You should use this command with your servers ID as well as other potential servers.

* **+ unwhitelistguild**
Usage: + unwhitelistguild (Server ID)
Removes server from whitelist so that invites leading to that server will be filtered  

* **+ togglezalgoallowed**
Toggle filtering of zalgo