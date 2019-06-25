# Who can execute commands?
1. The as _**BotAdmin**_ defined user can perform any command even without any permission in the database
2. Any User that has the permission _ExecuteCommands_. Every User added to Database gets assigned to the Role "Default-User" by default, which contains the _ExecuteCommands_ permission per default.

Any command requires at least the _ExecuteCommands_ permission. You can exclude any users, except BotAdmin, from executing commands by revoking their _ExecuteCommands_ permission.  

If no _Alias_ is mentioned the command doesn't have any aliases.
If no _Parameters_ is mentioned the command doesn't take any parameters.  
If no _Acceptance_ is mentioned the command is accepted in both private and public channels.  
If no _Requirements_ is mentioned the _ExecuteCommands_ permission is the minimum requirement to execute it.  
 
# Definitions
Words defined here will be highlighted with bold and italic.  
_**currentUser**_: The user who interacted with the bot using some of the bot commands below.  
_**BotAdmin**_: The user who is defined to be the owner or administrator of the bot. Already used above.

# Distinction
_Role_: A role that was assigned to a user or a group which gives them specific permissions for executing commands using the bot. **Unrelated to discord roles**.  
_Permission_: A permission required for executing some command using the bot. **Unrelated to discord permissions**   
# Stats Commands
### /nation
**Status:** supported since v2.3  
**Description:** Returns an Embed with nation stats  
**Data:** Category, Demonym2Plural, Flag, Fullname, Population, Region, Founded, LastActivity, Influence, WA-Status, Civil Rights, Economy, Political Freedom, EndorsementCount, Residency
 
### /region
**Status:** supported since v2.4  
**Description:** Returns an Embed with region stats  
**Data:** Name, NumNations, Delegate, DelegateInfluence, DelegateEndorsementCount, Founder, Founded, Flag, Power, Tags

# Management Commands
### /status
**Status:** supported since v2.2  
**Description:** Returns an Embed with current status information

### /ping
**Status:** supported since v2.2  
**Description:** Returns an Embed with current status information

### /sleep
**Status:** supported since v2.1  
**Description:** Sets the bot to nonreactive mode, for using production and development bots in parallel
**Parameters:** none
**Requirements:** _BotAdmin only_

### /wakeup
**Status:** supported since v2.1  
**Description:** Sets the bot into reactive mode, for using production and development bots in parallel
**Requirements:** _BotAdmin only_

### /shutdown
**Status:** supported since v2.0  
**Description:** Shuts the bot down, stops recruitment, logs it out of discord and exits the application
**Requirements:** _BotAdmin only_

## Permission Commands
### /checkUser  
**Status:** supported since v2.0  
**Description:** Returns permissions of a specified User  
**Parameters:** string discordUserId  
**Requirements:** _ManagePermissions_ permission  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.
**Planned:**  
* Support of mentions
* Returning roles currently assigned to that user
* Showing the source of that permission

### /checkPerm
**Status:** supported since v2.0   
**Description:** Returns all users who have been explicitly granted a specified permission
**Parameters:** int permissionId  
**Requirements:** _ManagePermissions_ permission  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.
**Planned:**  
* Support of permission names
* Support of role permissions
* Showing the source of that permission

### /grantPermission
**Status:** supported since v2.0  
**Description:** Explicitly grants a specified permission to a user.  
**Parameters:** string discordUserId, int permissionId  
**Acceptance:** in private channels only -> sending in public channels will cause the bot to delete the message and contact _**currentUser**_ via a private channel.  
**Requirements:** _ManagePermissions_ permission  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.
**Planned:**  
* Support of mentions
* Support of permission names
* Grant of permissions to roles

## Recruitment Commands
### /refresh
**Status:** supported since v2.0 (changed in v2.5 to no paramters)  
**Description:** Refresh the nation database for recruitment. Replies with the result of the action.  
**Parameters:** (no parameters since v2.5) string type, can be 'all','rejected' or 'new' 
**Requirements:** _AccessPending_ permission    

### /startRecruitment
**Status:** supported since v2.0  
**Description:** Starts the recruitment process
**Requirements:** _ManagePermissions_ permission    

### /stopRecruitment
**Status:** supported since v2.0  
**Description:** Stops the recruitment process
**Requirements:** _ManagePermissions_ permission    