Creation limits can be used to put flexible constraints on the number of warps players can create. You can limit how many warps a player can create: in total, privately, publicly or on certain worlds.

## Understanding Limits

Each limit consists of four values:

* The **total limit** controls how many warps in total a user can create, regardless if they are private or public.
* The **private limit** controls how many private warps a user can create.
* The **public limit** controls how many public warps a user can create.
* A list of **affected worlds** specifies which worlds are affected by this limit. All warps on the given worlds are counted for this limit, warps on other worlds not.

## Configuration

### General Setup

Limits need to enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `limits.enabled` | Controls whether limits are enabled. |

### Bukkit

On Bukkit limits are defined in the configuration file and then set via permissions. There is a **default limit** that applies for anybody who does not have a more specific limit. Since it acts as a fallback, it is always global.

Here is an example with three configured limits:

````YAML
limits:
  enabled: true
  defaultLimit:
    totalLimit: 1
    publicLimit: 1
    privateLimit: 1
  configuredLimits:
    regular:
      totalLimit: 4
      publicLimit: 4
      privateLimit: 4
      affectedWorlds:
      - town
      - jungle
    vip:
      totalLimit: 2
      publicLimit: 1
      privateLimit: 2
      affectedWorlds:
      - nether
    moderator:
      totalLimit: 10
      publicLimit: 5
      privateLimit: 5
````

* Users with the `regular` limit can create a total of 4 warps on `town` and `jungle`, regardless if public or private.
* Users with the `vip` limit can create a total of 2 warps in `nether`, while only 1 can be public.
* Users with the `moderator` limit can create a total of 10 warps, while only 5 can be public and 5 private. The `affectedWorlds`entry is omitted - this makes this limit global.

> **Attention:** World names are case sensitive.

To assign a configured limits to a player, she must have the corresponding `mywarp.limit.[LIMITNAME]` permission. For example, to assign the limit `moderator`, the player must have the `mywarp.limit.moderator` permission.

> **Attention:** Permissions are case sensitive.

Limit permissions are resolved in [lexicographical order](http://en.m.wikipedia.org/wiki/Lexicographical_order) (alphabetical order). If a player happens to have permission for two limits, the lexicographical first applies. This means that you **cannot name** the limits like you want to, but must name them in a way that takes the lexicographical ordering into account.

## Disobey permissions

Limits can be disobeyed via permissions:

| Permission | Effect |
| ----- | ----- |
|`mywarp.limit.disobey.[WORLDNAME].total` | Disobeys the total limit on this world. |
|`mywarp.limit.disobey.[WORLDNAME].private` | Disobeys the private limit on this world. |
|`mywarp.limit.disobey.[WORLDNAME].public` | Disobeys the public limit on this world. |
|`mywarp.limit.disobey.[WORLDNAME].*` | Disobeys all limits of this world. |
|`mywarp.limit.disobey.*` | Disobeys all limits on all worlds. |
