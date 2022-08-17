Here you can find all of MyWarp's permissions.

By default, users will have no permissions. OPs have all permissions, except those of specific limits, fees and timers since they already have the permissions to disobey these entirely.

## Group Support

### On Bukkit
Since Bukkit's official permission API does not support getting a player's group, MyWarp hooks into various permission plugins to resolve groups.

Out of the box, MyWarp supports:
* [Vault](http://dev.bukkit.org/server-mods/vault/),
* [bPermissions](http://dev.bukkit.org/server-mods/bpermissions/),
* [Group Manager](http://wiki.ess3.net/wiki/Group_Manager),
* [PermissionsEx](http://dev.bukkit.org/bukkit-plugins/permissionsex/),
* [LuckPerms](https://luckperms.net).

As a fallback, MyWarp checks if a player has the `group.[GROUPNAME]` permission. If you do not use a supported permissions plugin, and you do not want to use Vault, manually assign this permission to every group (many permission plugins also do this automatically).

## Permissions for Commands

### For Usage Commands
`mywarp.cmd.to`  

### For Management Commands
`mywarp.cmd.create-public`  
`mywarp.cmd.create-private`  
`mywarp.cmd.delete`  
`mywarp.cmd.update`  
`mywarp.cmd.welcome`

### For Informative Commands
`mywarp.cmd.assets.self`  
`mywarp.cmd.assets`  
`mywarp.cmd.list`  
`mywarp.cmd.info`  

### For Social Commands
`mywarp.cmd.give`  
`mywarp.cmd.give.direct`  
`mywarp.cmd.give.force`  
`mywarp.cmd.invite`  
`mywarp.cmd.invite.group`  
`mywarp.cmd.uninvite`  
`mywarp.cmd.uninvite.group`  
`mywarp.cmd.public`  
`mywarp.cmd.private`  

### For Utility Commands
`mywarp.cmd.help `  
`mywarp.cmd.point`  

### For Administrative Commands
`mywarp.cmd.player`  
`mywarp.cmd.reload`  
`mywarp.cmd.import`  

`mywarp.cmd.*` - all of the above.

## Warp Sign Permissions
`mywarp.sign.create.self`  
`mywarp.sign.create`  
`mywarp.sign.use`

`mywarp.sign.*` - all of the above.

## World Access Permissions
`mywarp.world-access.[WORLDNAME]`

`mywarp.world-access.*` - all of the above.

## Creation Limit Permissions
`mywarp.limit.[LIMITNAME]`

`mywarp.limit.disobey.[WORLDNAME].total`  
`mywarp.limit.disobey.[WORLDNAME].public`  
`mywarp.limit.disobey.[WORLDNAME].private`

`mywarp.limit.disobey.[WORLDNAME].*` - all of the above on the corresponding world.

`mywarp.limit.disobey.*` - all of the above.

## Economy Permissions
`mywarp.economy.[FEENAME]`  
`mywarp.economy.disobey`

## Timer Permissions
`mywarp.timer.[TIMERNAME]`  
`mywarp.timer.disobey`

`mywarp.timer.disobey.warmup-abort.damage`  
`mywarp.timer.disobey.warmup-abort.move`

`mywarp.timer.disobey.warmup-abort.*` - all of the above

## Override Permissions
`mywarp.override.use`  
`mywarp.override.modify`  
`mywarp.override.view`

`mywarp.override.*`

## Additional Permission Containers
`mywarp.*` - all permissions.
