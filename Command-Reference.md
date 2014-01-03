This list contains all commands used by MyWarp together with their permissions, divided by their function: basic management, social functions and, of course, admin related tasks. Arguments enclosed by relational operators (e.g. `<name>`) are required, while arguments enclosed by brackets (e.g. `[player]`) are optional. Normally an argument consist of one word - if multiple words are needed, the argument must be enclosed in double-quotes (e.g. `"This warp-name contains spaces."`).   
Some commands also use flags, a minus followed by a certain character, in order to provide additional, non required information or to modify the behaviour of the command. Some flags also take arguments. A flag-argument must always be entered right after the flag (e.g. `-w awesome-world`). Flags without arguments can be grouped together (e.g. you can write `-df` instead of `-d -f`), flag with arguments obviously not (e.g. `-w awesomeWorld -c myPlayer -p`).

Even if it says /warp here, remember that MyWarp has three build in aliases that you can you use together with these commands: `warp`, `mywarp`, and `mw`. Additional aliases can easily be created using bukkit's build-in [alias function](http://wiki.bukkit.org/Bukkit.yml#aliases).

All commands have an ingame help that explains usage and syntax. It can be called by using the command followed by a `-?`. So if you want to see the help-page of _/warp create_ you would type in: `/warp create -?`.

**Note:** All commands that use warps take into account if the user have the rights do use and/or modify this warp as described in the "[General Usage](How-MyWarp-Works)" article.

## Basic Commands
|command|permission|description|
|---|---|---|
|/warp &lt;name&gt;| ` mywarp.warp.basic.warp ` |Warps the player to &lt;name&gt;, if he may visit it.
|/warp create &lt;name&gt;<br/>/warp set &lt;name&gt;| ` mywarp.warp.basic.createpublic ` |Creates a new public warp called &lt;name&gt; in the player's current location.
| /warp pcreate &lt;name&gt; <br/> /warp pset &lt;name&gt; | ` mywarp.warp.basic.createprivate ` |Creates a new private warp called &lt;name&gt; in the player's current location.
| /warp delete &lt;name&gt; <br/> /warp remove &lt;name&gt; | ` mywarp.warp.basic.delete ` |Deletes the warp &lt;name&gt;.
|/warp update &lt;name&gt;| ` mywarp.warp.basic.update ` |Updates &lt;name&gt; to the player's current position.
|/warp welcome &lt;name&gt;| ` mywarp.warp.basic.welcome ` |Changes the welcome message of &lt;name&gt;. The player will be ask to enter the welcome message afterwards. <br/>The message can be made dynamic using special [variables](Translations#welcome-messages).
|/warp point [name]|`mywarp.warp.basic.compass`|Points the player's compass towards [name]. To reset the compass, the command can be used without specifying a warp.
|/warp assets [player] <br/> /warp pstats [player] <br/> /warp pinfo [player] <br/> /warp limits [player]| ` mywarp.warp.basic.assets ` <br/> ` mywarp.warp.basic.assets.other ` (for other players)|Lists all warps owned by the [player] together with the corresponding warp-limit.
|/warp list [-p] [-c creator] [-w world] [#]| `mywarp.warp.basic.list ` |Lists all warps a player can visit. Use [-c creator] to list warps of the given creator only and [-w world] to list warps of the given world only. If the warps should be listed by popularity, use [-p].
|/warp search [-p] &lt;name&gt;| ` mywarp.warp.basic.search ` |Searches for warps under the given &lt;name&gt;. Use [-p] if the warps should be listed by popularity.
|/warp info &lt;name&gt; <br/> /warp stats &lt;name&gt; | ` mywarp.warp.basic.info ` |Gives you all available information about &lt;name&gt;.
|/warp help [#]| ` mywarp.warp.basic.help ` |Displays the help menu.

## Social Commands
|command|permission|description|
|----|----|----|
|/warp accept|`mywarp.warp.soc.accept`|Accepts a warp that has been given to the player by another player.
|/warp give [-df] &lt;player&gt; &lt;name&gt;|`mywarp.warp.soc.give`<br/>`mywarp.warp.soc.give.direct` (to use `-d`)<br/>`mywarp.warp.soc.give.force` (to use `-f`)|Gives a player's warp &lt;name&gt; to &lt;player&gt;. Use [-d] to give the warp directly and [-f] to ignore warp limits (if enabled).<br/>**Hint:** Use `-df`` to give a warp to an offline player.
|/warp invite &lt;player&gt; &lt;name&gt;|`mywarp.warp.soc.invite`|Invites &lt;player&gt; to &lt;name&gt;.
|/warp invite &lt;g:group&gt; &lt;name&gt;|`mywarp.warp.soc.invite.group`|Invites all players in permission &lt;group&gt; to &lt;name&gt; ([group support](Permission-Reference#a-note-to-group-support) needs to be set correctly).
|/warp uninvite &lt;player&gt; &lt;name&gt;|`mywarp.warp.soc.uninvite`|Uninvites &lt;player&gt; from &lt;name&gt;.
|/warp uninvite &lt;group&gt; &lt;name&gt;|`mywarp.warp.soc.uninvite.group`|Uninvites all players in permission &lt;g:group&gt; to &lt;name&gt; ([group support](Permission-Reference#a-note-to-group-support) needs to be set correctly).<br/>**Attention:** Directly invited players out of the uninvited group can still use your warp.
|/warp public &lt;name&gt; |`mywarp.warp.soc.public`|Makes &lt;name&gt; public.
|/warp private &lt;name&gt; |`mywarp.warp.soc.private`|Makes &lt;name&gt; private.

##Admin Commands
|command|permission|description|
|----|----|----|
|/warp player &lt;player&gt; &lt;name&gt;|`mywarp.admin.warpto`|Warps &lt;player&gt; to &lt;name&gt; if the player who uses the command may visit it.
|/warp reload|`mywarp.admin.reload`|Reloads the configuration from disk.
|/warp import [-f] &lt; sqlite/mysql&gt;|`mywarp.admin.import`|Imports warps from &lt; sqlite/mysql&gt; into the current database. Existing warps are only overwritten unless [-f] is used. See the ["Data Connections"-articel](Data-Connections) for more informations.