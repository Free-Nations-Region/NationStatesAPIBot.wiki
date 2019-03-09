Commands that are not supported yet are marked with a *  
Permissions marked with * are currently not checked and only allowed to BotAdmin 
# List of Permissions
|Id   	|Name   |
|---	|---	|
|0   	|BotAdmin only|
|1   	|ExecuteCommands|
|2   	|AccessPending|
|3   	|ManagePermissions|
|4   	|ManageRoles|
|5   	|ManageRecruitment|
|6   	|SendTelegram|
# Uncategorized
|Command|Parameters|Permissions|Description|Details|
|---	|---	|---	|---|---	|
|/shutdown||0|Turns the bot off||
|/sleep||0|Sets the bot in non-reactive mode||
|/wakeup||0|Sets the bot in reactive mode again||
|/sendTelegram*|telegramId, secretKey, recipients|6|Sends an non-recruitment telegram to list of recipients||
# Management
|Command|Parameters|Permissions|Description|Details|
|---	|---	|---	|---	|---	|
|/status|-|1|Replies with an Embed with current status information|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#status)|
|/ping|-|1|Replies with an 'Pong !'|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#ping)|
## Permissions
|Command|Parameters|Permissions|Description|Details|
|---	|---	|---	|---	|---	|
|/checkUser|discordUserId|3*|Returns permissions of user|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#checkuser)|
|/checkPerm|permissionId|3*|Returns users who have a permission|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#checkperm)|
|/grantPermission|discordUserId, permissionId|3*|Grants a permission to a user|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#grantpermission)|

## Recruitment
|Command|Parameters|Permissions|Description|Details|
|---	|---	|---	|---	|---	|
|/refresh|all, rejected, new|5*|Refresh the nation database for the recruitment||
|/startRecruitment||5|Starts the recruitment process||
|/stopRecruitment||5|Stops the recruitment process||