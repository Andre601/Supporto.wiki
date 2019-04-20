[`t_settings prefix set <prefix>`]: #settings

This page list all available commands available in the bot.

## Prefix
The default prefix is `t_` and can be changed with [`t_settings prefix set <prefix>`].  
If you want to know the prefix, just mention the bot.

## Other important notes
* `Permission:` or `Permissions:` are permissions **you** require to run the command.
* The Bot requires `Read messages`, `Read message history`, `send Messages`, `embed Links`, `add Reactions`, `manage Roles` and `manage Channels` permission to function properly.  
Any additional permissions required for commands are listed under `Bot requires:` of the particular command.
* `<arguments>` are required and `[arguments]` are optional.

### [Bot](#category-bot)
* [Help](#help)
* [Info](#info)
* [Invite](#invite)
* [Stats](#stats)

### [Guild](#category-guild)
* [Guild](#guild-1)
* [Roles](#roles)

### [Tickets](#category-tickets)
* [Add](#add)
* [Remove](#remove)
* [Settings](#settings)

----
## Category: Bot
Commands about the bot.

### Help
> **Permission**: `None`
>
> **Aliases**:
> * `Commands`
> * `Command`
>
> **Arguments**:
> * `[Command]`

Lists all commands of the bot.  
You can mention a command after `help` to get more info about a specific command.

----
### Info
> **Permission**: `None`
>
> **Alias**:
> * `Information`
>
> **Arguments**: `None`

Gives basic information about the bot.

----
### Invite
> **Permission**: `None`
>
> **Aliases**:
> * `Links`
> * `Link`
>
> **Arguments**: `None`

Gives links for inviting the bot or for the Discord.

----
### Stats
> **Permission**: `None`
>
> **Aliases**:
> * `Stat`
> * `Statistics`
>
> **Arguments**: `None`

Shows some statistics about the bot.

----
## Category: Guild
Commands for stuff about the Guild (Discord) the bot is currently in.

### Guild
> **Permission**: `None`
>
> **Alias**:
> * `Server`
>
> **Arguments**: `None`

Shows basic information about the Guild (Discord).

----
### Roles
> **Permission**: `Manage Server*`
>
> **Aliases**:
> * `Role`
> * `Roles`
> * `ListRoles`
>
> **Arguments**: `None`

Lists all roles on the Guild, including their IDs (Can be used for the [`t_add role <roleID>`](#add) command).

`*`The command also works for users that have a role, that is set as a staff-role.

----
## Category: Tickets
Those commands can only used inside of ticket-channels.

### Add
> **Permission**: `Manage Server*`
>
> **Aliases**: `None`
>
> **Arguments**:
> * `member <memberID>`
> * `role <roleID>`

Adds a Member or a Role to the ticket.

`*`The command also works for users that have a role, that is set as a staff-role.

----
### Remove
> **Permission**: `Manage Server*`
>
> **Aliases**: `None`
>
> **Arguments**:
> * `member <memberID>`
> * `role <roleID>`

Removes a member or a role from the ticket.

`*`The command also works for users that have a role, that is set as a staff-role.

----
### Settings
> **Permission**: `Manage Server`
>
> **Alias**:
> * `Options`
>
> **Arguments**:
> * `category <set <categoryID>|reset>`
> * `channel <set <#channel>|reset>`
> * `dm <on|off>`
> * `log <set <#channel>|reset>`
> * `prefix <set <prefix>|reset>`
> * `role <set <roleID>|reset>`

Command for main settings of the bot.  
Running the command without any arguments shows the current settings the bot has for the Guild.

###### About the arguments:
* `category`
  * `set <category>`: Sets the category where tickets are created to provided one.
  * `resets`: Resets (Removes) the category.
* `channel`
  * `set <#channel>`: Sets the ticket-channel to the mentioned one. People can crate tickets in it by typing a message.
  * `reset`: Resets (Removes) the channel.
* `dm`
  * `on`: Enables sending the transcript of the channel after closing the ticket (Default).
  * `off`: Disabling transcripts being send.
* `log`
  * `set <#channel>`: Sets the log channel to the mentioned one. This channel logs certain Ticket-actions.
  * `reset`: Resets (Removes) the channel.
* `prefix`
  * `set <prefix>`: Sets the command prefix to the provided one.
  * `reset`: Resets the prefix to the default one (`t_`).
* `role`
  * `set <roleID>`: Registers a Role as "Staff-Role". Staff-Roles allow users with it to perform certain commands and actions.
  * `reset`: Reset (Remove) the Role.