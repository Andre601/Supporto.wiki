[Database.java]: https://github.com/Andre601/Supporto/blob/master/src/main/java/com/andre601/suggesto/utils/Database.java
[Supporto#main (L42-L47)]: https://github.com/Andre601/Supporto/blob/master/src/main/java/com/andre601/suggesto/Supporto.java#L42-L47  
[Supporto#getApi (L76-L78)]: https://github.com/Andre601/Supporto/blob/master/src/main/java/com/andre601/suggesto/Supporto.java#L76-L78  
[MessageUtils#updatePresence (L46)]: https://github.com/Andre601/Supporto/blob/master/src/main/java/com/andre601/suggesto/utils/MessageUtil.java#L46
[MIT-License]: https://github.com/Andre601/Supporto/blob/master/LICENSE

[RethinkDB]: https://rethinkdb.com

[Emotes.java]: https://github.com/Andre601/Supporto/blob/master/src/main/java/com/andre601/suggesto/utils/constants/Emotes.java

[discordbots.org]: https://discordbots.org

Some of you may want to self-host the bot on your own VPS/server.  
This page explains how you can self-host the bot for yourself.

## Requirements
Before you can start hosting it, you have to make sure, that the following requirements are met.
- [RethinkDB] is set up and running.
- Java 8 installed (The bot may work on later versions, but it's not guaranteed).

## Settings
After you made sure you have set up everything listed in the [Requirements](#requirements), you can start making settings.

### RethinkDB
In RethinkDB, you have to create a database called `suggesto` and tables with the names `guilds` (for general Guild-specific options), `tickets` (for ticket information) and `stats` (for general statistics). You can, of course, chose own names for both the database and the tables, but keep in mind that you have to update those names in the [Database.java] to prevent any possible errors.

An additional step you have to do is for the `stats` table.  
You have to add an entry there. The easiest way is to enable a connection to your VPS (Tunneling) and connect to `localhost:8080` (default setting. Use a different port if you changed it.). In the now open Dashboard, head to the `Data Explorer` and run the following command in it:  
```
r.db('suggesto').table('stats').insert({id: 'ticketsTotal', tickets: 0})
```  
Keep in mind that you have to replace the db-name and table-name if you choosed different ones.

### Changes to code
You can't just fork the repo, compile the code and run the bot. This will most likely cause errors on start.  
In order to use the bot, you have to remove (or comment out) certain section of the bot, to prevent errors to happen.
Those parts can be found at those locations:

- [Supporto#main (L42-L47)]
- [Supporto#getApi (L76-L78)]
- [MessageUtils#updatePresence (L46)]

This should pretty much prevent any kind of errors.

Next should you update [Emotes.java] with the values (emotes) of your choice.

### Config.json
The config.json has a lot of different settings in it.  
By default does the config look like this:  
> ```json
> {
>   "token": "TOKEN",
>   "id": "id",
>   "beta": "false",
>   "webhookURL": "webhookURL",
>   "api-token": "API-TOKEN",
> 
>   "db-ip": "127.0.0.1",
>   "db-name": "DBName",
> }
> ```
Not all settings are required to be filled out, in order to let the bot work properly.  
If you followed the steps from the [changes to code](#changes-to-code) section, you can ignore the following option:
- `api-token`: Used for the API-token of [discordbots.org]

The other options should be filled out, to prevent any errors, that could happen.  
`token` requires the token of your Bot. **Do not share and/or show your bots token in public!**  
`id` needs the ID of your bot.  
`webhook` requires a Discord webhook-url. The webhook is used to log guild joins and leaves of the bot.  
`db-ip` needs to be the IP of your RethinkDB database (should be localhost/127.0.0.1 by default).  
`db-name` is the name of your database, that contains the tables.

## Final words and information
With this things done, you should be able to host and run the bot on your own.  
Please keep in mind, that when hosting the bot on your own, you agree, that:
- You follow the [MIT-License]
- You **don't** ask for support of your self-hosted bot (I won't provide any support)
- You **don't** claim the bot, nor it's code as your very own (Basicly the same as following the MIT-license)