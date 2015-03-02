MyWarp allows you to restrict world access via warps. You may forbid using warps to travel from one world to another, or you may allow warp usage from one world to another, but not back.

Warps inaccessible from the current location are completely hidden. They are, for example, not visible when using the list or the info command.

## Configuration

World access control must be enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `settings.worldAccessControl` | Controls whether world access control are enabled. |

The system itself is controlled via permission:

| Permission | Effect |
|----|----|
|`mywarp.warp.world.[WORLDNAME]`|Allows usage of warps in the given world.
|`mywarp.warp.world.currentworld`|Allows usage of warps inside the user's current world, but not warps in other worlds.
|`mywarp.warp.world.*`|Allows usage of warp within all worlds.

> **Attention:** World names are case sensitive.
