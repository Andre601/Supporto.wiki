[Discord]: https://discord.gg/W79Pbaw  
[this question]: #how-do-i-set-up-the-ticket-system

This page contains answers to common questions and issues the user might have.  
If your question/issue isn't listed here, join our [Discord] and we can help you there.

----
> ### How do I change the prefix?

Run `{p}settings prefix set <new prefix>` ({p} being the currently used prefix) to change it.  
If you don't know what the current prefix is, mention the bot and it will tell you the prefix used in the Discord.

----
> ### How do I set up the ticket-system?

Supporto is slightly different in its Ticket-System than other bots.  
To set up and enable the system, first choose a channel where people should be able to create tickets in.  
You then run `t_settings channel set #channel` where `#channel` is the channel you want to use.  
You also have to make sure that the bot has permissions to manage channels, messages and roles.

----
> ### Can the tickets be in a different category?

Yes, they can!  
Use `t_settings category set <categoryID>` (replace `<categoryID>` with the ID of the category.) to set what category the tickets are stored in.  
Make sure the bot has the required permissions in this category. Channels created through this will have the perms set in the category.

----
> ### The bot doesn't create a ticket

There can be multiple reasons for that.
- You didn't set up a channel to create tickets. See [this question] for how to do so.
- You have `manage server` permission or you have a role that is set as staff-role. Messages of those people will be ignored on purpose to allow them making an info message. Use `!create` in your message to create a ticket.
- The bot doesn't have the required permissions needed.
- Your Discord reached the channel-limit. If that is the case then... wow...

----
> ### What exactly is the staff-role?

The staff role is a role you can register through `t_settings role set <roleID>` to allow people closing tickets of others without to give them dangerous permissions like `manage server`.  

----
> ### How can I make tickets private?

The best (and easiest) way to achieve that is by setting a category with the `t_settings category set` command and remove the `view text and voice channels` permission from `@everyone`.  
The bot will use the permissions from that category when creating a channel in it.

----
> ### What are the ticket-limits?

Default User: 1 ticket at a time.  
A user with `manage server` permission: Unlimited.

----
> ### Can I change the default `ticket-X` name?

Not directly. You can rename the channel after the creation, but there is no setting to change the default name used for the channel and there won't be any.

----
> ### Can I just delete the channel or would that cause issues?

You can just delete it. The bot will notice the deletion and remove the channel from its database.

----
> ### How can I disable that the bot sends DMs to me?

If you're the server owner or have the required permissions: `t_settings dm off`  
If you're a normal user: Either ask someone with the perms to change the settings or just disable receiving DMs from Server members on that particular Discord.

----
> ### Does the bot have a Log feature?

Yes. You can set a channel to log certain ticket actions with `t_settings log set #channel`  
Current actions that are being logged are:
- Creating tickets
- Deleting tickets
- Adding a Member to a ticket
- Removing a Member from a ticket
- Adding a Role to a ticket
- Removing a Role from a ticket

There is no actual logging of the messages in the ticket.  
The only thing where messages are logged is through the DM-transcript.

----
> ### How does the bot handle tickets?/What is stored in the database?

As soon as a user sends a message in a ticket-channel does Supporto check, if this user already has a ticket opened.  
If the user has, then Supporto will check if the user either has `manage server` permission or a staff-role.  
If that isn't the case then Supporto will deny the creation of the ticket.  
If the user has the permission or role, or he doesn't have a ticket open, Supporto will create a new channel, save the channel's ID and the authors ID to the database.  
If the ticket is closed (or deleted), will Supporto remove the info from the database.

Supporto won't log any messages nor other info than the above-mentioned one.

----
> ### What happens when a ticket-author leaves the Discord?

When the author of a ticket leaves the Discord, while his/her ticket is still open, does Supporto send a message about that in the specific ticket(S).  
When the user rejoins, will he/she be re-added to the ticket and a message about that will be sent in the ticket.