Commands that are not supported yet are marked with a *  
Permissions marked with * are currently not checked and only allowed to BotAdmin 
# Management
## Permissions
|Command|Parameters|Required Permissions|Short Description|Remarks|Details|
|---	|---	|---	|---	|---	|---	|
|/checkUser|discordUserId|ManagePermissions*|Returns permissions of user||[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#checkuser)|
|/checkPerm|permissionId|ManagePermissions*|Returns users who have a permission|||
|/addUser|discordUserId|BotAdmin only|Adds a user to the database|to be removed||
|/grantPermission|discordUserId, permissionId|ManagePermissions*|Grants a permission to a user|||