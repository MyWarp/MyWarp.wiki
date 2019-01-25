This article should give a brief overview on the core concepts and features that MyWarp provides and it will explain what makes MyWarp different from other plugins that provide a warp system.

## Player created Warps
The central idea that sets MyWarp apart from other plugins is that warps should be created and managed (to some extend) by players, rather than by admins so that the players create a flexible and dynamic network of warps. If a warp is no longer needed, the player removes it, if certain spot on the map suddenly becomes important, a player creates a warp to access it.

### Public versus Private Warps
However, in such a network, there are different needs a warp might full fill. For example, if a new town is build somewhere by the community, all players should be able to access it with a warp. But if a player builds a large house with a friend, probably not everyone should be able to access it. MyWarp's answer to this problem is the introduction of public and private warps:
* A **public warp** is a warp that everyone one the server can use. (Typically this is what other plugins provide, when they are offering warps.)
* A **private warp** is a warp that only the creator can access. (Some other plugins know this as 'home'.)

### Social functions
On top of this division, MyWarp integrates social functions. A private warp can be extended to a greater audience by allowing other players, or permission based groups, to use it. Likewise, if somebody is no longer welcome at a warp, he can be uninvited easily. Naturally, the state of warps can be changed from private to public or vise versa with a simple command. If needed, a warp can even be transferred to another player.

All these functions are available for the creator of a warp (and, of course, administrators via permissions). That means, you can easily combine a standard 'static' approach to warps with the dynamic, social player controlled approach. The static warps simply need to be created by administrators.

### Warps as a Network
To implement the idea of a global, dynamic and player controlled network, it important that players have ways to discover warps they might need. For example, MyWarp's `list` command lists allows to list all warps that match certain criteria, e.g. warps on a certain world, within a certain range or created by a certain player. Like all commands, **only the warps the user can use**, are actually displayed. A user will never see a warp he is not interested in.

But MyWarp takes it one step further: intelligent [auto-completion of warp names and popularity based suggestion](Dynamics) of matching warps make it incredibly easy to use existing or discover new warps.

Still, there is one downside of this approach: Each warps name **must be unique**.

## Admin Overrides
In a system controlled by its users, it is important that administrators can intervene, if needed. This can be configured via permissions:

| Permission | Effect |
| ---- | ---- |
| `mywarp.override.modify` | All warps can be modified, regardless if created by the user.|
| `mywarp.override.use` | All warps can be used, regardless if public or private.  |
| `mywarp.override.view` | All warps can be viewed, regardless if public or private. |

Additionally, MyWarp provides a lot of ways to limit or regulate usage of warps. For example, it can be connected with an external economy to charge for some functions, warp creation limits can be set up or cooldown and warmups can forbid a to frequent usage of warps - check the [overview](Home) for more information.

## Name Changes
Since February 2015, Minecraft allows registered players to change their name. Since version 3, MyWarp fully supports name changes by storing only the universal unique identifier of a player. In actions where the name is actually involved, MyWarp resolves this UUID on a best afford basis: If a player with the UUID is online or present in the cache, his name is displayed. If no such player could be found, the UUID is displayed.

In order to support name changes, MyWarp **does not** support servers in offline-mode.

## Further information
MyWarp has been around since January 2011. It was started by Taylor "tkelly" Kelly together with MyHome, a plugin that provides a self managing network of homes only. After tkelly left, MyWarp was continued by Arthur "flames" Mayer and later by Andy "spathzilla" F. who was joined by "_thee" soon after.

Since then it has undergone a lot of refactoring, functions have been added and improved. With version 3, MyWarp has been completely rewritten and allows to support multiple platforms.

MyWarp is open source and is available under the GNU General Public License v3.
