Every server owner may come to a point were he wants to limit how many warps a user can make. MyWarp allows you to regulate how many public warps, how many private warps and how many warps in total a user can make. Since version 2.6.4, limits can also be used per world or for sets of specific worlds.

While limits are globally enabled by default, the can be easily disabled, if they are not needed.

## Setup
MyWarp has a default limit that applies for all users. Additionally you can define more limits for certain users or groups and set them via permissions. In the config-file you will find a section labeled `limits`:

```YAML
limits:
  enabled: true
  configured-limits:
    default:
      totalLimit: 15
      publicLimit: 5
      privateLimit: 10
    user:
      totalLimit: 8
      publicLimit: 4
      privateLimit: 4
      affectedWorlds:
      - test-world
```

* `enabled` controls if the system is enabled,
* `configured-limits` contains all limits that are configured and usable via permissions.

Each limit consists of four values:
* `totalLimit` controls how many warps in total a user can create (public and private ones are counted),
* `publicLimit` controls how many public warps a user can create,
* `privateLimit` controls how many private warps a user can create.
* `affectedWorlds` a list of all worlds that are affected by this limit (only warps on this worlds are counted). This value is optional, if you do not set it, the limit is is effective on all worlds (global).

### Setting limits
By default, MyWarp comes with two limits. The `default` which is, as the name suggests, the default limit that applies for all users who do not have any other limit, and `user` which is an example of a custom limit that must be set via permissions.

To set a custom limit, users must have the corresponding `mywarp.limit.[LIMIT-NAME]` permission (for the user limit, this would be `mywarp.limit.user`). You can create as much of these custom limits as you need, just remember that you need to set every limit explicitly via the corresponding permission.

**Attention:** If a user happens to have two contradicting limits, the limits are prioritized via alphabetical order using their names. So if a user has permissions for two limit-sets `awesome` and `boring`, the limits defined for awesome apply.

### World-Specific Setup
If you need per-world limits, you will need to configure several custom limits and set them as described above. The logic behind the system is similar to the one used by plugins such as Multiverse-Inventories, so you may find things familiar.

As said above, all limits are global unless configured otherwise. If you want a limit to be affective for certain worlds only, you need to specify all affected worlds in the `affectedWorlds` list. The limit will then only take warps on worlds specified here into account.

**Attention:** World names are case sensitive.

In most situations, you may want to have one limit effective for one world, and another effective for two other worlds. To archive this, you would need to create one custom limit that is effective on the first world only and another custom limit that is effective one the two later worlds only. Than you would need to give users permissions for **both**, as both apply just on different worlds.

It is possible, all through not encouraged, to have limits that overlap each other, meaning a user is affected by two limits in a specific world. When being in this world, the limits are prioritized via alphabetical order using their names as described above. When being in another world where only one of the two overlapping limits is affective, it also counts the warps created on the former world. 
Warps do not belong to one limit, but are counted for all limits that apply for the creator on this world.

A note about the default limit: It is, and will always be, global and therefore acts as a fallback. In proper multi-world setups, you want to make sure that no user can fall back on the default limit, but uses the custom, per-world limits instead.

## Bypass Creation Limits
Users can bypass certain limit types or all limits, both either on specific worlds or globally:

|permission|description|
|----|----|
|mywarp.limit.disobey.[WORLDNAME].total|User can disobey all total limits that affect him on the given WORLD|
|mywarp.limit.disobey.[WORLDNAME].public| User can disobey all public limits that affect him on the given WORLD|
|mywarp.limit.disobey.[WORLDNAME].private| User can disobey all private limits that affect him on the given WORLD|
|mywarp.limit.disobey.[WORLDNAME].*|User can disobey all limits (total, public and private) on the given WORLD|
|mywarp.limit.disobey.total|User can disobey total limits, globally|
|mywarp.limit.disobey.public|User can disobey public limits, globally|
|mywarp.limit.disobey.private|User can disobey private limits, globally|
|mywarp.limit.disobey.*|User can disobey all limits, globally|

Once again, world names are case sensitive.

**Attention:** Limits can also be bypassed when using the [give-command](Command-Reference#social-commands) with its [f] flag. If you set up limits, make sure that regular players do NOT have the corresponding `mywarp.warp.soc.give.force` permission that is included in the `mywarp.warp.soc.*` permission-set!

## Examples
All users can create 10 warps. It is up on their own if these warps are private or public:

```YAML
default:
  totalLimit: 10
  publicLimit: 10
  privateLimit: 10
```

Users with the `mywarp.limit.example` permission can create up to 10 warps, but only 2 of these can be public. However, 10 private warps are possible:

```YAML
example:
  totalLimit: 10
  publicLimit: 2
  privateLimit: 10
```

Users with the `mywarp.limit.per-world-example` permission can create 10 warps in total in worlds called main-world and nether. However, only 8 of these warps can be public and 2 can be private:

```YAML
per-world-example:
  totalLimit: 10
  publicLimit: 8
  privateLimit: 2
  affectedWorlds:
  - main-world
  - nether
```