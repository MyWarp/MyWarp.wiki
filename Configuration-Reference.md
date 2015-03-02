This article summarizes the different configuration options in the configuration file.

## General Settings

| Configuration Node | Effect |
| ---- | ---- |
| `settings.controlWorldAccess` | See world access. |
| `settings.preloadChunks` | If set, MyWarp will try to force load unloaded chunks before teleporting a player there. This can help if the player is stuck in the air after beeing teleported. | |
| `settings.teleportHorses` | If set, tamed horses ridden be players will be teleported, when warps are used. |
| `settings.showTeleportEffect` | If set, players who use warps disappear in a poof of smoke. |
| `localization.defaultLocale` | The default locale. It acts as fallback if per player localizations are not used or a player does not have a valid locale. |
| `localization.perPlayer` |  If set, the localization will be requested using the locale of each individual player. |
| `teleportSafety.enabled` | See [[teleport safety|Teleport-Safety]]. |
| `teleportSafety.searchRadius` | |
| `warpSigns.enabled` | See [[warp signs|Warp-Signs]]. |
| `warpSigns.identifier` | |
| `mysql.enabled` | See [[data connections|Data-Connections]]. |
| `mysql.dsn` | |
| `mysql.username` | |
| `mysql.password` | |
| `limits.enabled` | See [[creation limits|Creation-Limits]]. |
| `limits.defaultLimit` | |
| `timers.enabled` | See [[warmups and cooldowns|Warmups-and-Cooldowns]]. |
| `timers.warpCooldown.notifyOnFinish` | |
| `timers.warpWarmup.abortOnDamage` | |
| `timers.warpWarmup.abortOnMove`  | |
| `timers.warpWarmup.notifyOnStart` | |
| `timers.defaultTimer` | |
| `economy.enabled` | See [[economy and fees|Economy-and-Fees]].
| `economy.informAfterTransaction` | |
| `economy.defaultFee` | |

## Default Configuration

### Bukkit

On Bukkit, the configuration uses the [YAML](https://en.wikipedia.org/wiki/YAML) format. If you encounter any errors, please check the syntax of your configuration with a [YAML validator](http://instantyaml.appspot.com/).

The default configuration can be found [here](https://github.com/TheE/MyWarp/blob/master/mywarp-bukkit/src/main/resources/config.yml).
