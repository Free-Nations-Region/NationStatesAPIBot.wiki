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
|6   	|GenerateOVCCodes|

# Uncategorized
|Command|Alias|Parameters|Permissions|Description|Details|
|---	|---	|---	|---	|---|---	|
|/shutdown|/stop|-|0|Turns the bot off|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#shutdown)|
|/sleep|-|-|0|Sets the bot in non-reactive mode|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#sleep)|
|/wakeup|-|-|0|Sets the bot in reactive mode again|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#wakeup)|

# Statistics

|Command|Alias|Parameters|Permissions|Description|Details|
|---	|---	|---	|---	|---	|---	|
|/nation|/n|nationName|1|Replies with some basic stats about the specified nation|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#nation)|
|/region|/r|regionName|1|Replies with some basic stats about the specified region|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#region)|
|/nationsendorsed|/ne|nationName|1|Replies with all nation names which endorsed the specified nation ||

# Management
|Command|Alias|Parameters|Permissions|Description|Details|
|---	|---	|---	|---	|---	|---	|
|/status|-|-|1|Replies with an Embed with current status information|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#status)|
|/ping|-|-|1|Replies with an 'Pong !'|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#ping)|
|/ovc|-|Some identifier|6|Replies via dm with an 15-character ownership verification code||

## Permissions
|Command|Alias|Parameters|Permissions|Description|Details|
|---	|---	|---	|---	|---	|---	|
|/checkUser|-|discordUserId|3|Returns permissions of user|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#checkuser)|
|/checkPerm|-|permissionId|3|Returns users who have a permission|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#checkperm)|
|/grantPermission|-|discordUserId, permissionId|3|Grants a permission to a user|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#grantpermission)|

## Recruitment
|Command|Alias|Parameters|Permissions|Description|Details|
|---	|---	|---	|---	|---	|---	|
|/refresh|-|-|2|Refresh the nation database for the recruitment|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#refresh)|
|/rn|-|nation count|5|Returns the specified number of nations who would receive recruitment telegrams||
|/rns|-|-|1|Returns the status of the current running /rn command||
|/startRecruitment|-|-|5|Starts the recruitment process|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#startrecruitment)|
|/stopRecruitment|-|-|5|Stops the recruitment process|[Link](https://github.com/drehtisch/NationStatesAPIBot/wiki/Command-Documentation#startrecruitment)|