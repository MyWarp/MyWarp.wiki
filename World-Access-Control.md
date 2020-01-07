You can restrict which worlds a player can access using warps. For example, you can forbid using warps to travel from one world to another, or you may allow warp usage from one world to another, but not back.

Warps inaccessible from the current location remain completely hidden. They are not visible when using the list or the info command.

## Configuration

World access control must be enabled in the configuration file:

| Configuration Node | Effect |
| ---- | ---- |
| `settings.worldAccessControl` | Controls whether world access control is enabled. |

The system itself is controlled via permission:

| Permission | Effect |
|----|----|
|`mywarp.world-access.[WORLDNAME]`| Allows usage of warps in the given world. |
|`mywarp.world-access.*`| Allows usage of warp within all worlds. |

> **Attention:** World names are case sensitive.
