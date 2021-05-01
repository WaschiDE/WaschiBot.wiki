Welcome to the WaschiBot wiki!
## Project-Structure:

bot
* [Bot](https://github.com/WaschbaerDE/WaschiBot/wiki/Bot)
* administration
  * SetQuoterRank
* database
  * DatabaseConnector
* events
  * AddQuoteEvent
  * HelpEvent
  * PingEvent
  * RandomPictureEvent
  * RandomQuoteEvent
* listeners
  * CommandListener
  * MessageLogger
  * MessageReadEvent
* logger
  * ExecuteSqlCommand
  * SqlWriter
* secrets
  * DatabaseSecrets
  * Token
* util
  * CheckUserHasRole
  * GetRoleIdsFromEvent

lowercase = package | "highercase" = class

[Flowchart](https://gitmind.com/app/flowchart/a302241167)