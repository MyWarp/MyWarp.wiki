If you want to limit how often you users use warps, you may want to use cooldowns and/or warmups. Basically this system forces users to wait a certain time before they are teleported or before they can teleport again. The whole system is very flexible and should cover any possible setup.

## Setup
You can find every setting for warmups/cooldowns in the config-file in the `timers` section. They are disabled by default:

    timers:
      enabled: false
      coolDownNotify: false
      warmUpNotify: true
      abortOnMove: false
      abortOnDamage: false
      cooldowns:
        default: 15
        user: 30
      warmups:
        default: 15
        user: 30

* `enabled` controls if the system is enabled,
* `coolDownNotify` if enabled user will receive a message when they have cooled down and can warp again,
* `warmUpNotify` if enabled user will receive a message that informs them that they are now warming up when upon using _/warp_,
* `abortOnMove` if enabled users must not move while warming up or there warmup will be cancelled,
* `abortOnDamage` if enabled users must not take damage from any source while warming up or there warmup will be cancelled,
* `cooldowns` all defined cooldowns (see below),
* `warmups` all defined warmups (see below).

The way cooldowns and warmups are assigned is very similar to the way used to assign [creation limits](https://github.com/TheE/MyWarp/wiki/Creation-Limits). The values defined under `default` apply for all users, those defined under other terms such as `user` apply only for those who have the corresponding `mywarp.cooldown.[COOLDOWN-NAME]`  (here: `mywarp.cooldown.user`) and respectively `mywarp.warmup.[WARMUP-NAME]` (here: `mywarp.warmup.user`) permission. You can define as much individual limits here as you need.

If a user happens to have two sets, they are prioritized via alphabetical order. So if a user has both, `mywarp.cooldown.awesome` and `mywarp.cooldown.boring` permissions, the cooldown defined for awesome applies.

## Bypass Warmup/Cooldowns
Users can easily bypass warmups and/or cooldowns, if they have the corresponding permission:

|permission|description|
|----|----|
|mywarp.cooldown.disobey|Users are not affected by any cooldown
|mywarp.warmup.disobey|Users are not affected by any warmup
|mywarp.warmup.disobey.dmgabort|User's warmup is not aborted when he takes damage during warmup
|mywarp.warmup.disobey.moveabort|User's warmup is not aborted when he moves during warmup

Please note that by default ops have all these permissions and are not affected by any cooldown or warmup.

## Examples
All users have to wait 15 seconds before they are teleported to their warp. Afterwards they cannot use /warp for one minute:

    cooldowns:
      default: 60
    warmups:
      default: 15

Users with `mywarp.cooldown.example` and `mywarp.warmup.example` are teleported directly, but must wait two minutes before they can use /warp again:

    cooldowns:
      example: 120
    warmups:
      example: 0
