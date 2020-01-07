Cooldowns and warmups can be used to make players wait before or after using warps.

## Understanding Timers

Timers define how long a warmup or cooldown runs. They are defined in seconds.

* **Warp cooldowns** put a cooldown on a user **after** warps are used. During the cooldown, warps cannot be used again.
* **Warp warmups** put a warmup on a user **before** a warp is used. When a player issues the `/to` command, she has to wait for the warmup to end before being teleported.

## Configuration

### General setup

Timers need to enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `timers.enabled` | Controls whether timers are enabled |
| `timers.forSigns` | If enabled, timers are also used for [warp signs](Warp-Signs). |
| `timers.warpCooldown.notifyOnFinish` | If enabled, the user is notified after his cooldown ended. |
| `timers.warpWarmup.abortOnDamage` | If enabled, the warmup is aborted if the user moves. |
| `timers.warpWarmup.abortOnMove` | If enabled, the warmup is aborted if the user takes damage. |
| `timers.warpWarmup.notifyOnStart` | If enabled, the user is notified when her warmup starts. |

### On Bukkit

On Bukkit, timers are defined in the configuration file and then set via permission. There is a **default timer** that applies for anybody who does not have a more specific timer.

Here is an example with one configured timer:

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
* Users affected by the `vip` timer need to cool down 10 seconds after using a warp. Note that the `warpWarmup` entry is omitted, which automatically sets them to `0`.

To assign a configured timer to a player, he must have the corresponding `mywarp.timer.[TIMERNAME]` permission. For example, to have the fees defined under `vip` above, a user must have the `mywarp.timer.vip` permission.

> **Attention:** Permissions are case-sensitive.

Timer permissions are resolved in [lexicographical order](http://en.m.wikipedia.org/wiki/Lexicographical_order) (alphabetical order). If a user happens to have permission for two timers, the lexicographical first applies. This means that you **cannot name** the timers like you want to, but must name them in a way that takes the lexicographical ordering into account.

## Disobey permissions

Timers can be disobeyed via permissions:

| Permission | Effect |
|----|----|
| `mywarp.timer.disobey` | No timer applies. |
| `mywarp.timer.disobey.warmup-abort.*` | Warmups are never aborted. |
| `mywarp.timer.disobey.warmup-abort.damage` | Warmups are not aborted if the player takes damage. |
| `mywarp.timer.disobey.warmup-abort.move` | Warmups are not aborted if the player moves. |
