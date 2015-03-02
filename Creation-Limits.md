MyWarp allows you to limit the amount of warps users can make. You can limit how many warps in total, how many private, how many public and how many warps on certain worlds a user can create.

## Limit

Each limit consists of four distinct values:

* The **total limit** controls how many Warps in total a user can create. This simply counts all Warps by a user, regardless if they are private or public.
* The **private limit** controls how many private Warps a user can create.
* The **public limit** controls how many public warps a user can create.
* A list of **affected worlds** specifies which worlds are affected by this limit. All warps on the given worlds are counted for this limit, warps on other worlds not.

## Configuration

### General setup

Limits need to enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `limits.enabled` | Controls whether limits are enabled. |

### Bukkit

On Bukkit limits are defined in the configuration file and than set via permission. There is a **default limit** that applies for anybody who does not have a more specific limit. Since it acts like a fallback it is always global.

An example with three configured limits would look like this:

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

To have one of the configured limits, a user must have the corresponding `mywarp.limit.[LIMITNAME]` permission. So, for example, to have the limit defined under `moderator` above, a user must have the `mywarp.limit.moderator` permission.

> **Attention:** Permissions are case-sensitive.

Limit permissions are resolved in [lexicographical order](http://en.m.wikipedia.org/wiki/Lexicographical_order). If a user happens to have permission for two limits, the lexicographical first applies.

## Disobey permissions

Limits can be disobeyed via permissions:

| Permission | Effect |
| ----- | ----- |
|`mywarp.limit.disobey.[WORLDNAME].total` | The total limit does not apply on this world. |
|`mywarp.limit.disobey.[WORLDNAME].private` | The private limit does not apply on this world. |
|`mywarp.limit.disobey.[WORLDNAME].public` | The public limit does not apply on this world. |
|`mywarp.limit.disobey.[WORLDNAME].*` | No limit applies on this world. |
|`mywarp.limit.disobey.total` | The total limit does not apply anywhere. |
|`mywarp.limit.disobey.private` | The private limit does not apply anywhere. |
|`mywarp.limit.disobey.public` | The public limit does not apply anywhere. |
|`mywarp.limit.disobey.*` | No limit applies anywhere. |
