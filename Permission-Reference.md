This list contains all Permissions that are used by MyWarp, including the command-related permissions. See the ["Command Reference"](Command-Reference) for a more detailed list of per-command permissions.

By default, users will have absolutely no permissions, you need to assign them via a permissions plugin of your choice. OPs have all permissions, except those that would not made sense (OP hast the permission to create an unlimited number of warps, so he does not need permissions for a certain limit).

## A Note To Group Support
Group support for the (un)invitation is done via permissions. The only problem is that bukkit's permission API does not provide any way of getting the group of a player, so MyWarp needs to hook into the permission plugin directly for that.

Out-of-the-box, MyWarp supports [bPermissions](http://dev.bukkit.org/server-mods/bpermissions/), [PermissionsEx](http://dev.bukkit.org/server-mods/permissionsex/) and [Group Manager](http://wiki.ess3.net/wiki/Group_Manager) plus almost any other permissions plugin existing via [Vault](http://dev.bukkit.org/server-mods/vault/). If you use an unsupported plugin and do not want to use Vault, MyWarp has some sort of backup-system. Just assign every permissions-group the `mywarp.group.[GROUPNAME]` node. Group (un)invitation will than use the name provided here to determine if a player is in a group or not.

## Command Permissions
* **[Basic Command Permissions:](Command-Reference#basic-commands)**

`mywarp.warp.basic.warp`  
`mywarp.warp.basic.createpublic`  
`mywarp.warp.basic.createprivate`  
`mywarp.warp.basic.delete`  
`mywarp.warp.basic.update`  
`mywarp.warp.basic.welcome`  
`mywarp.warp.basic.compass`  
`mywarp.warp.basic.assets`  
`mywarp.warp.basic.list`  
`mywarp.warp.basic.search`  
`mywarp.warp.basic.info`  
`mywarp.warp.basic.help`  

`mywarp.basic.*` - all of the above.

* **[Social Command Permissions:](Command-Reference#social-commands)**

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

* **[Admin Command Permissions:](Command-Reference#admin-commands)**

`mywarp.admin.warpto`  
`mywarp.admin.reload`  
`mywarp.admin.import`  

`mywarp.admin.*` - all of the above.

## Admin Permissions
[`mywarp.admin.accessall`](How-MyWarp-Works#admin-overrides)  
[`mywarp.admin.modifyall`](How-MyWarp-Works#admin-overrides)  

[`mywarp.admin.*`](How-MyWarp-Works#admin-overrides) - all of the above.

## Creation Limit Permissions
[mywarp.limit.disobey.[WORLDNAME].total](Creation-Limits#bypass-creation-limits)
[mywarp.limit.disobey.[WORLDNAME].public](Creation-Limits#bypass-creation-limits)
[mywarp.limit.disobey.[WORLDNAME].private](Creation-Limits#bypass-creation-limits)

[mywarp.limit.disobey.[WORLDNAME].*](Creation-Limits#bypass-creation-limits) - all of the above on the corresponding world

[mywarp.limit.disobey.total](Creation-Limits#bypass-creation-limits)
[mywarp.limit.disobey.public](Creation-Limits#bypass-creation-limits)
[mywarp.limit.disobey.private](Creation-Limits#bypass-creation-limits)

[mywarp.limit.disobey.*](Creation-Limits#bypass-creation-limits) - all of the above

[`mywarp.limit.[LIMITNAME]`](Creation-Limits#limits)  
[`mywarp.limit.total.unlimited`](Creation-Limits#bypass-creation-limits)  
[`mywarp.limit.private.unlimited`](Creation-Limits#bypass-creation-limits)  
[`mywarp.limit.public.unlimited`](Creation-Limits#bypass-creation-limits)  

[`mywarp.limit.unlimited`](Creation-Limits) - all of the above.

## Economy Permissions
[`mywarp.economy.[ECONOMYNAME]`](Economy-Support#setup)  
[`mywarp.economy.free`](Economy-Support#bypass-fees-completely)  

## Warmup/Cooldown Permissions
[`mywarp.cooldown.[COOLDOWN]`](Warmups-and-Cooldown#setup)  
[`mywarp.cooldown.disobey`](Warmups-and-Cooldowns#bypass-warmupcooldowns)  
[`mywarp.warmup.[WARMUP]`](Warmups-and-Cooldown#setup)  
[`mywarp.warmup.disobey`](Warmups-and-Cooldown#bypass-warmupcooldowns)  
[`mywarp.warmup.disobey.dmgabort`](Warmups-and-Cooldown#bypass-warmupcooldowns)  
[`mywarp.warmup.disobey.moveabort`](Warmups-and-Cooldown#bypass-warmupcooldowns)  

## World Access Permissions
[`mywarp.warp.world.[WORLDNAME]`](World-Access#setup-and-permissions)  
[`mywarp.warp.world.currentworld`](World-Access#setup-and-permissions)  

[`mywarp.warp.world.*`](World-Access#setup-and-permissions) - all of the above.

## Warp Sign Permissions`  
[`mywarp.warp.sign.create`](Warp-Signs#permissions)  
[`mywarp.warp.sign.create.all`](Warp-Signs#permissions)  
[`mywarp.warp.sign.use`](Warp-Signs#permissions)  

[`mywarp.warp.sign.*`](Warp-Signs#permissions) - all of the above.

## Additional Permission Containers
`mywarp.warp.*` - all permissions prefixed with `mywarp.warp`  
`mywarp.*` - all MyWarp permissions