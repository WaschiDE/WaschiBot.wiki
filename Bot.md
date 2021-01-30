# Bot - main method
[Sourcecode](https://github.com/WaschbaerDE/WaschiBot/blob/master/src/main/java/me/name/bot/Bot.java)
## Initialization
```
jda = JDABuilder.createLight(BOTTOKEN, GatewayIntent.GUILD_MESSAGES)                
                .build();
```
**There were other initialization-methodes used in dv8tion, which DON'T work anymore!** 

Is the main method to initialize a discord-bot in java. As you can see in this project you can add basic informations by calling methodes in front of the `.build()` e.g. you can use `.setStatus()` or `.setActivity()`. For the entry `BOTTOKEN` you have to add the token of your bot. You will find this at  [the discord developer portal](https://discord.com/developers/applications). I also use a seperate class to seperate the location of the token from the methode for safetyreasons, so you can push your project with out deleting the token everytime.

## AddEventListener
```
jda.addEventListener(new Event()); 
```
This is used to add an EventListener to the `jda` we created on top of the main method. You can add multiple EventListeners, from multiple Eventtypes. They are listed in [the documentation of the api](https://ci.dv8tion.net/job/JDA/javadoc/net/dv8tion/jda/api/hooks/ListenerAdapter.html). We will use some in the progression of this program.

## Additions
```
...
import me.name.bot.listeners.MessageLogger;
import net.dv8tion.jda.api.JDA;
import net.dv8tion.jda.api.JDABuilder;
import net.dv8tion.jda.api.OnlineStatus;
import net.dv8tion.jda.api.entities.Activity;
import net.dv8tion.jda.api.requests.GatewayIntent;
```
Make sure to import all classes at top! In case you use an IDE it won't be a problem as it takes care of this.
