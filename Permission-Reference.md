This list contains all Permissions that are used by MyWarp, including the command-related permissions. See the ["Command Reference"](https://github.com/TheE/MyWarp/wiki/Command-Reference) for a more detailed list of per-command permissions.

By default, users will have absolutely no permissions, you need to assign them via a permissions plugin of your choice. OPs have all permissions, except those that would not made sense (OP hast the permission to create an unlimited number of warps, so he does not need permissions for a certain limit).

## A Note To Group Support
Group support for the (un)invitation is done via permissions. The only problem is that bukkit's permission API does not provide any way of getting the group of a player, so MyWarp needs to hook into the permission plugin directly for that.

Out-of-the-box, MyWarp supports [bPermissions](http://dev.bukkit.org/server-mods/bpermissions/), [PermissionsEx](http://dev.bukkit.org/server-mods/permissionsex/) and [Group Manager](http://wiki.ess3.net/wiki/Group_Manager) plus almost any other permissions plugin existing via [Vault](http://dev.bukkit.org/server-mods/vault/). If you use an unsupported plugin and do not want to use Vault, MyWarp has some sort of backup-system. Just assign every permissions-group the `mywarp.group.[GROUPNAME]` node. Group (un)invitation will than use the name provided here to determine if a player is in a group or not.

## Command Permissions
* **[Basic Command Permissions:](https://github.com/TheE/MyWarp/wiki/Command-Reference)**

`mywarp.warp.basic.warp`  
`mywarp.warp.basic.createpublic`  
`mywarp.warp.basic.createprivate`  
`mywarp.warp.basic.delete`  
`mywarp.warp.basic.update`  
`mywarp.warp.basic.welcome`  
`mywarp.warp.basic.compass`  
`mywarp.warp.basic.list`  
`mywarp.warp.basic.list`  
`mywarp.warp.basic.search`  
`mywarp.warp.basic.help`  

`mywarp.basic.*` - all of the above.

* **[Social Command Permissions:](https://github.com/TheE/MyWarp/wiki/Command-Reference)**

`mywarp.warp.soc.give`  
`mywarp.warp.soc.invite`  
`mywarp.warp.soc.invite.group`  
`mywarp.warp.soc.uninvite`  
`mywarp.warp.soc.uninvite.group`  
`mywarp.warp.soc.public`  
`mywarp.warp.soc.private`  

`mywarp.warp.soc.*` - all of the above.

* **[Admin Command Permissions:](https://github.com/TheE/MyWarp/wiki/Command-Reference)**

`mywarp.admin.warpto`  
`mywarp.admin.reload`  
`mywarp.admin.import`  

`mywarp.admin.*` - all of the above.

## Admin Permissions
[`mywarp.admin.accessall`](https://github.com/TheE/MyWarp/wiki/How-MyWarp-Works#admin-overrides)  
]`mywarp.admin.modifyall`](https://github.com/TheE/MyWarp/wiki/How-MyWarp-Works#admin-overrides)  

[`mywarp.admin.*`](https://github.com/TheE/MyWarp/wiki/How-MyWarp-Works#admin-overrides) - all of the above.

## Creation Limit Permissions
[`mywarp.limit.total.unlimited`](https://github.com/TheE/MyWarp/wiki/Creation-Limits)  
[`mywarp.limit.private.unlimited`](https://github.com/TheE/MyWarp/wiki/Creation-Limits)  
[`mywarp.limit.public.unlimited`](https://github.com/TheE/MyWarp/wiki/Creation-Limits)  
[`mywarp.limit.LIMITNAME`](https://github.com/TheE/MyWarp/wiki/Creation-Limits)  

[`mywarp.limit.unlimited`](https://github.com/TheE/MyWarp/wiki/Creation-Limits) - effectively unlimited permissions.

## Economy Permissions
[`mywarp.economy.ECONOMYNAME`](https://github.com/TheE/MyWarp/wiki/Economy-Support)  
[`mywarp.economy.free`](https://github.com/TheE/MyWarp/wiki/Economy-Support)  

## Warmup/Cooldown Permissions
[`mywarp.cooldown.disobey`](https://github.com/TheE/MyWarp/wiki/Warmups-and-Cooldowns)  
[`mywarp.cooldown.[COOLDOWN]`](https://github.com/TheE/MyWarp/wiki/Warmups-and-Cooldown)  
[`mywarp.warmup.disobey`](https://github.com/TheE/MyWarp/wiki/Warmups-and-Cooldown)  
[`mywarp.warmup.disobey.dmgabort`](https://github.com/TheE/MyWarp/wiki/Warmups-and-Cooldown)  
[`mywarp.warmup.disobey.moveabort`](https://github.com/TheE/MyWarp/wiki/Warmups-and-Cooldown)  
[`mywarp.warmup.[WARMUP]`](https://github.com/TheE/MyWarp/wiki/Warmups-and-Cooldown)  

## World Access Permissions
[`mywarp.warp.world.[WORLDNAME]`](https://github.com/TheE/MyWarp/wiki/World-Access)  
[`mywarp.warp.world.currentworld`](https://github.com/TheE/MyWarp/wiki/World-Access)  

[`mywarp.warp.world.*`](https://github.com/TheE/MyWarp/wiki/World-Access) - all of the above.

## Warp Sign Permissions`  
[`mywarp.warp.sign.create`](https://github.com/TheE/MyWarp/wiki/Warp-Signs)  
[`mywarp.warp.sign.create.all`](https://github.com/TheE/MyWarp/wiki/Warp-Signs)  
[`mywarp.warp.sign.use`](https://github.com/TheE/MyWarp/wiki/Warp-Signs)  

[`mywarp.warp.sign.*`](https://github.com/TheE/MyWarp/wiki/Warp-Signs) - all of the above.

## Additional Permission Containers
`mywarp.warp.*` - all permissions prefixed with `mywarp.warp`  
`mywarp.*` - all MyWarp permissions
