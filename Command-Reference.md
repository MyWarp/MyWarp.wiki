This list contains all commands used by MyWarp together with their permissions, divided by their function: basic management, social functions and, of course, admin related tasks. Even if it says /warp here, remember that MyWarp has three build in aliases that you can you use together with these commands: `warp`, `mywarp`, and `mw`.

All commands have an ingame help that explains usage and syntax. It can be called by using the command followed by a _?_. So if you want to see the help-page of _/warp create_ you would type in: `/warp create ?`.

All commands that use warps take into account if the user have the rights do use and/or modify this warp as described in the "General Usage" article.

## Basic Commands
|command|permission|description|
|----|----|----|
|/warp [name]|mywarp.warp.basic.warp|Warps to [name]
|/warp create/set [name]|mywarp.warp.basic.createpublic|Creates a new public warp at your current location
|/warp pcreate [name]|mywarp.warp.basic.createprivate|Creates a new private warp at your current position
|/warp delete/remove [name]|mywarp.warp.basic.delete|Deletes the warp [name]
|/warp update [name]|mywarp.warp.basic.update|Updates the warp [name] with your current position
|/warp welcome [name]|mywarp.warp.basic.welcome|Changes the welcome message for warp [name]
|/warp point [name]|mywarp.warp.basic.compass|Points your compass at warp [name]
|/warp list [player/own] [#]|mywarp.warp.basic.list|If no [player] is given, it will list all warps you have access to. If a [player] is provided, it will list all warps created by this player you have access to. You do not need to provide the full player name, MyWarp will try to auto-complete it.
|/warp slist |mywarp.warp.basic.list|List all warps you have access to on one page (hMod style)
|/warp search [query]|mywarp.warp.basic.search|Searches for a warp you have access to using the provided [query]
|/warp help (#)|mywarp.warp.basic.help| Displays help for all commands the user can use

## Social Commands
|command|permission|description|
|----|----|----|
|/warp give [player] [name]|mywarp.warp.soc.give|Gives your warp [name] to [player]
|/warp invite [player] [name]|mywarp.warp.soc.invite|Invites [player] to your warp [name]
|/warp invite [g:group] [name]|mywarp.warp.soc.invite.group|Invites all players in permission [group] to your warp [name] - if [group support](https://github.com/TheE/MyWarp/wiki/Permission-Reference) is set correctly
|/warp uninvite [player] [name]|mywarp.warp.soc.uninvite|Uninvites [player] from your warp [name]
|/warp uninvite [g:group] [name]|mywarp.warp.soc.uninvite.group|Uninvites all players in permission [group] to your warp [name] - if [group support](https://github.com/TheE/MyWarp/wiki/Permission-Reference) is set correctly. Please note that invited players still can use your warp.
|/warp public [name]|mywarp.warp.soc.public|Makes your warp [name] public
|/warp private [name]|mywarp.warp.soc.private|Makes your warp [name] private

##Admin Commands
|command|permission|description|
|----|----|----|
|/warp player [player] [name]|mywarp.admin.warpto|Warps [player] to warp [name]
|/warp reload|mywarp.admin.reload|Reloads the configuration
|/warp import [sqlite/mysql]|mywarp.admin.import|Import warps out of [sqlite/mysql] into the current database - see the ["Data Connections"-articel](https://github.com/TheE/MyWarp/wiki/Data-Connections) for more informations.