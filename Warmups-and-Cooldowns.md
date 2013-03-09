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

To enable the system, set `enabled` to `true`. If you enable `coolDownNotify`, users will get an information when they have cooled down, enabling `warmUpNotify` will inform users that they are now warming up when using /warp. `abortOnMove` allows you to abort any warmups when the user moves while warming up, `abortOnDamage`  will abort any running warmup when the user takes damage from any source.

The way cooldowns and warmups are assigned is very similar to the way used to assign creation limits. The values defined under `default` apply for all users, those defined under `user` apply only for those who have the corresponding `mywarp.cooldown.user` and respectively `mywarp.warmup.user` permission. You can define as much individual limits here as you need. If a user happes to have two sets, they are prioritized via alphabetical order, so if a user has both, `mywarp.cooldown.awesome` and `mywarp.cooldown.boring` permissions, the cooldown defined for awesome applies.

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
