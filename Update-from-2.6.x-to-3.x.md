This article will guide through the process of updating from MyWarp 2 to MyWarp 3.

## Perquisites
Before updating, make backups of your old database and the configuration file.

Even if you can find a list of changed configuration nodes below, it is absolutely **recommended to start with a new configuration** and port your old settings manually.

## Changes

* **Database:** MyWarp 3 comes with a completely redesigned database layout. Old warps are **not** converted automatically, but can be imported with a command. Please see the corresponding [[section|Data-Connections#Migrating from versions prior to 3.0]] in the data-connections article.

* **Configuration:** Some configuration options where changed or removed:

| Old Configuration Node | New Configuration Node |
| ---- | ---- |
| `settings.loadChunks` | `settings.preloadChunks` |
| `settings.warpEffect` | `settings.showTeleportEffect` |
| `dynamics.suggestWarps` | _Removed, the function can no longer be disabled._
| `mysql.host` | _Removed, use `mysql.dsn` instead._
| `mysql.port` | _Removed, use `mysql.dsn` instead._
| `mysql.database` | _Removed, use `mysql.dsn` instead._
| `mysql.table` | _Removed._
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

* **Localization:** Localizations now use Properties resource bundles, any text formatting has been removed to support multiple platforms. There is no way to convert old YAML resource bundles, as syntax and keys have changed drastically.

* **Notable changes for users**:
 * The `/warp search <query>` command was removed in favor of `/warp list -n <query>`.
 * Command arguments that contain spaces must now be enclosed by quotes or double quotes, e.g. `"spaces are awesome"`.
 * It is recommended to use the `/to <name>` command to use warps. The old `/warp <name>` command is still supported, though.
 * Internally MyWarp only stores unique IDs to fully support name changes. Whenever a name is needed, the stored unique ID is resolved: If a cached name is found, it is used or displayed. If none is found, the warp is either ignored or the unique ID is displayed instead.
