# Who can execute commands?
1. The as _**BotAdmin**_ defined user can perform any command even without any permission in the database
2. Any User that have the permission _ExecuteCommands_. Every User added to Database gets assigned to the Role "Default-User" by default, which contains the _ExecuteCommands_ permission per default.

Any command requires at least the _ExecuteCommands_ permission. You can exclude any users, except BotAdmin, from executing commands by revoking their _ExecuteCommands_ permission.
# Definitions
Here defined words will be highlighted bold and italic.  
_**currentUser**_: The user who interacted with the bot using some of the bot commands below.  
_**BotAdmin**_: The user who is defined to be the owner or administrator of the bot. Already used above.

# Distinction
_Role_: Means a role that was assigned to a user or a group user which gives them specific permissions on executing commands on the bot. **But this doesn't mean or is related to discord roles**.  
_Permission_: Means a permission required for executing some command on the bot. **But this doesn't mean or is related to discord permissions**   
# Management Commands
## Implemented
### /status
**Status:** supported since v2.2  
**Description:** Returns an Embed with current status information
**Parameters:** none
**Acceptance:** in public and private channels  
**Requirements:** _ExecuteCommands_ permission  

### /ping
**Status:** supported since v2.2  
**Description:** Returns an Embed with current status information
**Parameters:** none
**Acceptance:** in public and private channels  
**Requirements:** _ExecuteCommands_ permission  

# Permission Commands
## Implemented
### /checkUser  
**Status:** supported since v2.0  
**Description:** Returns permissions of a specified User  
**Parameters:** string discordUserId  
**Acceptance:** in public and private channels  
**Requirements:** _ManagePermissions_ permission  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.
**Planned:**  
* Support of mentions
* Returning roles currently assigned to that user
* Showing the source of that permission
### /checkPerm
**Status:** supported since v2.0   
**Description:** Returns all users who have a specified permission explicitly granted  
**Parameters:** int permissionId  
**Acceptance:** in public and private channels  
**Requirements:** _ManagePermissions_ permission  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.
 
**Planned:**  
* Support of permission names
* Support of role permissions
* Showing the source of that permission
### /grantPermission
**Status:** supported since v2.0  
**Description:** Grants a specified permission explicitly to a user.  
**Parameters:** string discordUserId, int permissionId  
**Acceptance:** in private channels only -> sending in public channels will cause the bot to delete the message and contact _**currentUser**_ via a private channel.  
**Requirements:** _ManagePermissions_ permission  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.
**Planned:**  
* Support of mentions
* Support of permission names
* Grant of permissions to roles
## Not yet implemented
### /checkMe
**Status:** Not yet implemented  
**Description:** Returns the permissions of the _**current User**_  
**Parameters:** None  
**Acceptance:** in public and private channels  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.
**Planned:**  
* Returning roles currently assigned to the _**currentUser**_
* Showing the source of that permission  
### /checkRole
**Status:** Not yet implemented  
**Description:** Returns permissions of a specified Role  
**Parameters:** int roleId  
**Acceptance:** in public and private channels  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.  
**Planned:**
* Return users who are assigned to that role
### /revokePermission
**Status:** Not yet implemented  
**Description:** Revokes a specified permission from a user.
**Parameters:** string discordUserId, int permissionId  
**Acceptance:** in private channels only -> sending in public channels will cause the bot to delete the message and contact _**currentUser**_ via a private channel.  
**Requirements:** _ManagePermissions_ permission  
**Remarks:** Response is only sent in private channel. If no private channel with _**currentUser**_ exists one will be created.  
**Planned:**  
* Support of mentions
* Support of permission names
* Revoke of permissions of roles
  