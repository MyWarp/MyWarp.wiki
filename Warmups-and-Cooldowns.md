MyWarp allows you to create cooldowns and warmups that run after or before a certain feature is used. At the moment, only usage of warps is supported.

## Timers

Timers define how long a warmup or cooldown runs. The definition is written in seconds.

* The `warpCooldown` timer defines, how long a user needs to cooldown *after* warps where used.
* The `warpWarmup` timer defines, how long a user needs to warmup *before* he is teleported to a warp.

## Configuration

### General setup

Timers need to enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `timers.enabled` | Controls whether timers are enabled |
| `timers.warpCooldown.notifyOnFinish` | If enabled, the user is notified after his cooldown ended. |
| `timers.warpWarmup.abortOnDamage` | If enabled, the warmup is aborted if the user moves. |
| `timers.warpWarmup.abortOnMove` | If enabled, the warmup is aborted if the user takes damage. |
| `timers.warpWarmup.notifyOnStart` | If enabled, the user is notified when his warmup starts. |

### On Bukkit

On Bukkit, timers are defined in the configuration file and than set via permission. There is a **default timer** that applies for anybody who does not have a more specific timer.

An example with one configured timer looks like this:

````YAML
timers:
  enabled: true
  warpCooldown:
    notifyOnFinish: false
  warpWarmup:
    abortOnDamage: false
    abortOnMove: false
    notifyOnStart: true
  defaultTimer:
    warpCooldown: 15
    warpWarmup: 15
  configuredTimers:
    vip:
      warpCooldown: 10
````

* User affected by the default timer need to cool down 15 seconds after using a warp and warm up 15 seconds before using a warp.
* Users affected by the `vip` timer need to cool down 10 seconds after using a warp. Note that the `warpWarmup` entry is omitted, witch automatically sets them to `0`.

To have one of the configured timers, a user must have the corresponding `mywarp.timer.[TIMERNAME]` permission. So, for example, to have the fees defined under `vip` above, a user must have the `mywarp.timer.vip` permission.

> **Attention:** Permissions are case-sensitive.

Timer permissions are resolved in [lexicographical order](http://en.m.wikipedia.org/wiki/Lexicographical_order). If a user happens to have permission for two timers, the lexicographical first applies.

## Disobey permissions

Timers can be disobeyed via permissions:

| Permission | Effect |
|----|----|
| `mywarp.timer.disobey` | No timer applies. |
| `mywarp.timer.disobey.warmup-abort.*` | Every enabled abort condition does not abort the user's warmup. |
| `mywarp.timer.disobey.warmup-abort.damage` | Even if enabled, a warmup is not aborted if the user takes damage. |
| `mywarp.timer.disobey.warmup-abort.move` | Even if enabled, a warmup is not aborted if the user moves. |
