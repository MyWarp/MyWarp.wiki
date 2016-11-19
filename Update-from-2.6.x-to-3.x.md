This article will guide through the process of updating from MyWarp 2 to MyWarp 3.

## Perquisites
Before updating, make backups of your old database and the configuration file.

## Changes

### Database:
MyWarp 3 comes with a completely redesigned database layout. Old warps are **not** converted automatically, but can be imported with a command. Please see the corresponding [[section|Warp-Storage#migrating-from-versions-prior-to-30]] in the data-connections article.

### Configuration:
Several configuration nodes have been removed or changed. It is absolutely **recommended to start with a new configuration** and port your old settings manually.

| Old (2.6) Configuration Node | New (3.0) Configuration Node |
| ---- | ---- |
| `settings.loadChunks` | _Removed, the function can no longer be disabled._ |
| `settings.warpEffect` | `settings.showTeleportEffect` |
| `dynamics.suggestWarps` | _Removed, the function can no longer be disabled._
| `mysql.enabled` |  _Removed, use `storage.url` to control the used database instead._
| `mysql.host` | _Removed, use `storage.url` instead._
| `mysql.port` | _Removed, use `storage.url` instead._
| `mysql.database` | _Removed, use `storage.schema` instead._
| `mysql.table` | _Removed._
| `mysql.username` | _Removed, use `storage.user` instead._
| `mysql.password` | _Removed, use `storage.password` instead._
| `warpSafety.enabled` | `teleportSafety.enabled`
| `warpSafety.searchRadius` | `teleportSafety.teleportRadius`
| `warpSafety.teleportHorses` | `settings.teleportHorses`
| `warpSafety.teleportLeashed` | _Removed._
| `limits.configured-limits` | `limits.configuredLimits`
| `limits.configured-limits.default` | `limits.defaultLimit` |
| `timers.coolDownNotify` | `timers.warpCooldown.notifyOnFinish` |
| `timers.warmUpNotify` | `timers.warpWarmup.notifyOnStart` |
| `timers.abortOnMove` | `timers.warpWarmup.abortOnMove` |
| `timers.abortOnDamage` | `timers.warpWarmup.abortOnDamage` |
| `timers.cooldowns` | _Removed, use `timers.configuredTimers` instead._ |
| `timers.warmups` | _Removed, use `timers.configuredTimers` instead._ |
| `timers.cooldowns.default` | _Removed, use `timers.defaultTimer` instead._ |
| `timers.warmups.default` | _Removed, use `timers.defaultTimer` instead._ |
| `economy.fees` |  `economy.configuredFees`<br/>_Note that the configuration has changed._ |
| `economy.fees.default` |  `economy.defaultFee`<br/>_Note that the configuration has changed._ |
| `dynmap.layer.hideByDefault` | `dynmap.layer.hiddenByDefault` |

### Localization:
Localizations now use Properties resource bundles, any text formatting has been removed to support multiple platforms. There is no way to convert old YAML resource bundles, as syntax and keys have changed drastically.

### Permissions:

Permission has been completely revamped with MyWarp 3. This change was necessary because 'bags' like `mywarp.warp.soc.*` were no longer usable due to added functionality via flags that most normal users _should_ not have. Additionally the new permissions are ready for systems that use an implicit inheritance logic.

Below you can find a table of old and new permissions.

| Old (2.6) Permission | New (3.0) Permission |
| ---- | ---- |
| `mywarp.warp.basic.*` | _Removed._ |
| `mywarp.warp.basic.warp` | `mywarp.cmd.to` |
| `mywarp.warp.basic.createpublic` | `mywarp.cmd.create-public` |
| `mywarp.warp.basic.createprivate` | `mywarp.cmd.create-private` |
| `mywarp.warp.basic.delete` | `mywarp.cmd.delete` |
| `mywarp.warp.basic.update` | `mywarp.cmd.update` |
| `mywarp.warp.basic.welcome` | `mywarp.cmd.welcome` |
| `mywarp.warp.basic.compass` | `mywarp.cmd.point` |
| `mywarp.warp.basic.assets` | `mywarp.cmd.assets.self` |
| `mywarp.warp.basic.assets.other` | `mywarp.cmd.assets` |
| `mywarp.warp.basic.list` | `mywarp.cmd.list` |
| `mywarp.warp.basic.search` | _The command has been removed._ |
| `mywarp.warp.basic.info` | `mywarp.cmd.info` |
| `mywarp.warp.basic.help` | `mywarp.cmd.help` |
| `mywarp.warp.soc.*` | _Removed._ |
| `mywarp.warp.soc.accept` | _The command has been removed._ |
| `mywarp.warp.soc.give` | `mywarp.cmd.give` |
| `mywarp.warp.soc.give.direct` | `mywarp.cmd.give.direct` |
| `mywarp.warp.soc.give.force` | `mywarp.cmd.give.force` |
| `mywarp.warp.soc.invite` | `mywarp.cmd.invite` |
| `mywarp.warp.soc.invite.group` | `mywarp.cmd.invite.group` |
| `mywarp.warp.soc.uninvite` | `mywarp.cmd.uninvite` |
| `mywarp.warp.soc.uninvite.group` | `mywarp.cmd.uninvite.group` |
| `mywarp.warp.soc.public` | `mywarp.cmd.public` |
| `mywarp.warp.soc.private` | `mywarp.cmd.private` |
| `mywarp.admin.warpto` | `mywarp.cmd.player` |
| `mywarp.admin.reload` | `mywarp.cmd.reload` |
| `mywarp.admin.import` | `mywarp.cmd.import` |
| `mywarp.warp.world.*` | `mywarp.world-access.*` |
| `mywarp.warp.world.[WORLDNAME]` | `mywarp.world-access.[WORLDNAME]` |
| `mywarp.warp.world.currentworld` | _Removed._ |
| `mywarp.warp.sign.*` | `mywarp.sign.*` |
| `mywarp.warp.sign.create` | `mywarp.sign.create.self` |
| `mywarp.warp.sign.create.all` | `mywarp.sign.create` |
| `mywarp.warp.sign.use` | `mywarp.sign.use` |
| `mywarp.admin.*` | _Removed._ |
| `mywarp.admin.accessAll` | `mywarp.override.use` _and_ `mywarp.override.view` |
| `mywarp.admin.modifyAll` | `mywarp.override.modify` |
| `mywarp.economy.free` | `mywarp.economy.disobey` |
| `mywarp.limit.disobey.total` | _Removed, use `mywarp.limit.disobey.[WORLDNAME].total` instead._ |
| `mywarp.limit.disobey.public` | _Removed, use `mywarp.limit.disobey.[WORLDNAME].public` instead._ |
| `mywarp.limit.disobey.private` | _Removed, use `mywarp.limit.disobey.[WORLDNAME].private` instead._ |
| `mywarp.cooldown.[COOLDOWN]` | _Use `mywarp.timer.[IDENTIFIER]` instead._ |
| `mywarp.cooldown.disobey` | _Use `mywarp.timer.disobey` instead._ |
| `mywarp.warmup.[WARMUP]` | _Use `mywarp.timer.[IDENTIFIER]` instead._ |
| `mywarp.warmup.disobey` | _Use `mywarp.timer.disobey` instead._ |
| `mywarp.warmup.disobey.dmgabort` | `mywarp.timer.disobey.warmup-abort.damage` |
| `mywarp.warmup.disobey.moveabort` | `mywarp.timer.disobey.warmup-abort.move` |
| `mywarp.group.[GROUPNAME]` | `group.[GROUPNAME]` |

### Notable changes for users:
* The `/warp search <query>` command was removed in favor of `/warp list -n <query>`.
* Warps with names that contain spaces must now be enclosed by quotes or double quotes when used in commands, e.g. `/warp info "spaces are awesome"`.
* It is recommended to use the `/to <name>` command to use warps. The old `/warp <name>` command is still supported, though.
* Internally MyWarp only stores unique IDs to fully support name changes. Whenever a name is needed, the stored unique ID is resolved: If a cached name is found, it is used or displayed. If none is found, the warp is either ignored or the unique ID is displayed instead.