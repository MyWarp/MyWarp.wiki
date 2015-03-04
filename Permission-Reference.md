This list contains all Permissions that are used by MyWarp.

By default, users will have no permissions. OPs have all permissions, except those of specific limits, fees and timers since they already have the corresponding disobey permissions.

## Group Support

### On Bukkit
Since Bukkit's official permission API does not support getting a player's group, MyWarp provides hooks into various permission plugins to resolve groups.

Out of the box MyWarp supports:
* [Vault](http://dev.bukkit.org/server-mods/vault/),
* [bPermissions](http://dev.bukkit.org/server-mods/bpermissions/),
* [Group Manager](http://wiki.ess3.net/wiki/Group_Manager),
* [PermissionsEx](http://dev.bukkit.org/bukkit-plugins/permissionsex/),
* Any plugin that manages Bukkit's SuperPerms by checking if a player has the `group.[GROUPNAME]` permission. So if a non-supported permission plugin is used and Vault is not an option, manually assign this permission to every group.

## Command Permissions

### Usage Command Permissions:
`mywarp.warp.basic.warp`  

### Management Command Permissions:
`mywarp.warp.basic.createpublic`  
`mywarp.warp.basic.createprivate`  
`mywarp.warp.basic.delete`  
`mywarp.warp.basic.update`  
`mywarp.warp.basic.welcome`  

### Informative CommandPermissions:
`mywarp.warp.basic.assets`  
`mywarp.warp.basic.list`  
`mywarp.warp.basic.search`  
`mywarp.warp.basic.info`

### Utility Command Permissions:
`mywarp.admin.warpto`  
`mywarp.warp.basic.help`  
`mywarp.warp.basic.compass`

### Social Command Permissions:
`mywarp.warp.soc.accept`  
`mywarp.warp.soc.give`  
`mywarp.warp.soc.give.direct`  
`mywarp.warp.soc.give.force`  
`mywarp.warp.soc.invite`  
`mywarp.warp.soc.invite.group`  
`mywarp.warp.soc.uninvite`  
`mywarp.warp.soc.uninvite.group`  
`mywarp.warp.soc.public`  
`mywarp.warp.soc.private`  

`mywarp.warp.soc.*` - all of the above.

### Administrative Command Permissions:

`mywarp.admin.reload`  
`mywarp.admin.import`

## State Permissions
`mywarp.admin.accessall`  
`mywarp.admin.modifyall`

## Creation Limit Permissions
`mywarp.limit.[LIMITNAME]`

`mywarp.limit.disobey.[WORLDNAME].total`  
`mywarp.limit.disobey.[WORLDNAME].public`  
`mywarp.limit.disobey.[WORLDNAME].private`

`mywarp.limit.disobey.[WORLDNAME].*` - all of the above on the corresponding world.

`mywarp.limit.disobey.total`  
`mywarp.limit.disobey.public`  
`mywarp.limit.disobey.private`

`mywarp.limit.disobey.*`

## Economy Permissions
`mywarp.economy.[FEENAME]`  
`mywarp.economy.disobey`

## Warmup/Cooldown Permissions
`mywarp.timer.[TIMERNAME]`  
`mywarp.timer.disobey`  
`mywarp.warmup.disobey.dmgabort`  
`mywarp.warmup.disobey.moveabort`

## World Access Permissions
`mywarp.warp.world.[WORLDNAME]`  
`mywarp.warp.world.currentworld`

`mywarp.warp.world.*` - all of the above.

## Warp Sign Permissions
`mywarp.warp.sign.create`  
`mywarp.warp.sign.create.all`  
`mywarp.warp.sign.use`  

`mywarp.warp.sign.*` - all of the above.

## Additional Permission Containers
`mywarp.admin.*` - all permissions prefixed with `mywarp.admin`.  
`mywarp.warp.basic.*` - all permissions prefixed with `mywarp.warp.basic`.  
`mywarp.warp.*` - all permissions prefixed with `mywarp.warp`.  
`mywarp.*` - all permissions.
