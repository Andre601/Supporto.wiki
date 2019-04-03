This page list all available commands available in the bot.

## Prefix
The default prefix is `t_` and can be changed with the [prefix command].  
If you want to know the prefix, just mention the bot.

## Other important notes
* `Permission:` or `Permissions:` are permissions **you** require to run the command.
* The Bot requires `Read messages`, `Read message history`, `send Messages`, `embed Links`, `add Reactions`, `manage Roles` and `manage Channels` permission to function properly.  
Any additional permissions required for commands are listed under `Bot requires:` of the particular command.
* `<arguments>` are required and `[arguments]` are optional.

### Bot
* [Help]
* [Info]
* [Invite]
* [Stats]




## Category: Bot
Commands about the bot.

### Help
> **Permission**: `None`  
> **Bot requires**:  `None`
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
> **Bot requires**: `None`
>
> **Alias**:
> * `Information`
>
> **Arguments**: `None`

Gives basic information about the bot.

----
### Invite
> **Permission**: `None`  
> **Bot requires**: `None`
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
> **Bot requires**: `None`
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
> **Bot requires**: `None`
>
> **Alias**:
> * `Server`
>
> **Arguments**: `None`

Shows basic information about the Guild (Discord).

----
### Roles
> **Permission**: `Manage Server*`  
> **Bot requires**: `None`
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
> **Bot requires**: `None`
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
> **Bot requires**: ``
>
> **Aliases**: `None`
>
> **Arguments**:
> * `member <memberID>`
> * `role <roleID>`

Removes a member or a role from the ticket.

`*`The command also works for users that have a role, that is set as a staff-role.