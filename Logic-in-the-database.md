# Logic in the database

There are 4 tables in the database at the moment. To log all chats which are send in any discordchannel the bot is listening to.

## database_discord_waschibot
### tables
* t_guild_message
* t_guild
* t_channel
* t_user
* t_quote
* t_permission

### t_guild_message
This is the main table for loged messages.

Columns:
* id
* guildId
* channelId
* memberId
* messageId
* messageContent
* datetime


### t_guild
This is the table to save the guildnames per time.

Columns:
* id
* guildId
* guildName
* datetime_start
* datetime_end

### t_channel
This is the table to save the channelnames per time.

Columns:
* id
* channelId
* channelName
* datetime_start
* datetime_end

### t_user
This is the table to save the usernames per time.

Columns:
* id
* userId
* userName
* datetime_start
* datetime_end

### t_quote
This is the table to save quotes with the guild they are send in.

Columns:
* id
* guildId
* commiterId
* quotedId
* quoteContent
* datetime


### t_permission
This is the table to handle the persmissions per guild.

Columns:
* id
* guildId
* userId
* permissionId

permissionId:
* 0 - null
* 1 - Admin
* 2 - Mod
* 3 - AddQuotes

