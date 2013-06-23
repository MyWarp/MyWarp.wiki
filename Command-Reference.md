This list contains all commands used by MyWarp together with their permissions, divided by their function: basic management, social functions and, of course, admin related tasks. Even if it says /warp here, remember that MyWarp has three build in aliases that you can you use together with these commands: `warp`, `mywarp`, and `mw`.

All commands have an ingame help that explains usage and syntax. It can be called by using the command followed by a _?_. So if you want to see the help-page of _/warp create_ you would type in: `/warp create ?`.

All commands that use warps take into account if the user have the rights do use and/or modify this warp as described in the "General Usage" article.

## Basic Commands
|command|permission|description|
|---|---|---|
|/warp [name]|mywarp.warp.basic.warp|Warps to [name]
|/warp create/set [name]|mywarp.warp.basic.createpublic|Create a new public warp called [name] at your current position
|/warp pcreate/pset [name]|mywarp.warp.basic.createprivate|Create a new private warp called [name] at your current position
|/warp delete/remove [name]|mywarp.warp.basic.delete|Delete the warp [name]
|/warp update [name]|mywarp.warp.basic.update|Update [name] to your current position
|/warp welcome [name]|mywarp.warp.basic.welcome|Change the welcome message of [name]. You will be ask to enter the welcome message afterwards. The message can be made dynamic using special [variables](Translations#welcome-messages).
|/warp point [name]|mywarp.warp.basic.compass|Point your compass to [name]
|/warp list [-p] [-c creator] [-w world] [#]|mywarp.warp.basic.list|List the warps you can visit. Use [-c creator] to list warps of the given creator only and [-w world] to list only warps in the given world. If the warps should be listed by popularity, use [-p].
|/warp slist [-p] [-c creator] [-w world]|mywarp.warp.basic.list|List the warps you can visit on one page. Use [-c creator] to list warps of the given creator only and [-w world] to list only warps in the given world. If the warps should be listed by popularity, use [-p].
|/warp search [-p] [name]|mywarp.warp.basic.search|Searches for a warp you have access to using the provided [name]. Use [-p] to sort the results by popularity rather than alphabetically.
|/warp info [name]|Gives all available informations about [name]|mywarp.warp.basic.info
|/warp help [#]|mywarp.warp.basic.help|Displays the help menu with all usable commands

## Social Commands
|command|permission|description|
|----|----|----|
|/warp accept|Accepts a warp that has been given by another player|mywarp.warp.soc.accept
|/warp give [-df] [player] [name]|mywarp.warp.soc.give|Give your warp [name] to [player]. Use [-d] to give the warp directly and [-f] to ignore warp limits, if enabled (also usable if you want to give a warp to offline users).
|/warp invite [player] [name]|mywarp.warp.soc.invite|Invite [player] to [name]
|/warp invite [g:group] [name]|mywarp.warp.soc.invite.group|Invites all players in permission [group] to [name] - if [group support](Permission-Reference#a-note-to-group-support) is set correctly
|/warp uninvite [player] [name]|mywarp.warp.soc.uninvite|Uninvites [player] from [name]
|/warp uninvite [g:group] [name]|mywarp.warp.soc.uninvite.group|Uninvites all players in permission [group] to [name] - if [group support](Permission-Reference#a-note-to-group-support) is set correctly. Please note that invited players still can use your warp.
|/warp public [name]|mywarp.warp.soc.public|Make [name] a public warp
|/warp private [name]|mywarp.warp.soc.private|Make [name] a private warp

##Admin Commands
|command|permission|description|
|----|----|----|
|/warp player [player] [name]|mywarp.admin.warpto|Warps [player] to [name]
|/warp reload|mywarp.admin.reload|Reloads the configuration
|/warp import [-f] [sqlite/mysql]|mywarp.admin.import|Import warps out of [sqlite/mysql] into the current database - see the ["Data Connections"-articel](Data-Connections) for more informations. Existing warps are not overwritten unless [-f] is used.