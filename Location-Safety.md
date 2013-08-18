While warps will (nearly) always always point to a safe location when they are created, this may change later on. Because of that, MyWarp contains a safety check that will check the warps just before a players is teleported there. If they are unsafe it tries to find a safe location close to it, informs the user and teleports him there. Even if the system is fully optional it is enabled by default.

## Configuration
Even if the system is fully optional it is enabled by default:

    warpSafety:
      enabled: true
      searchRadius: 5
      verticalTolerance: 5
      teleportHorses: true
      teleportLeashed: false

* `enabled` controls if the system is enabled - if not, warp safety is not checked at all,
* `searchRadius` the horizontal radius around a location in blocks in which a safe location should be searched (see below for a more detailed explanation),
* `verticalTolerance` the vertical radius around a location in blocks in which a safe location should be searched (see below for a more detailed explanation).
* `teleportHorses` whether horses used by the teleported player should be teleported too
* `teleportLeashed` whether entities leashed by the teleported player should be teleported too

**Attention:** Do not set the `searchRadius` and the `verticalTolerance` to high - as intensive usage might lag or (for really big numbers) even crash the server. The default values are normally fine.

## How The Check Works
To understand what the configuration values do, you will need to have a brief understanding of how the algorithm works, that is used to find the closest safe location. As a side note, it is strongly inspired by the one used by [Multiverse](http://dev.bukkit.org/server-mods/multiverse-core/).

![Location Safety (Horizontally)](http://dev.bukkit.org/media/images/52/951/mywarp_location-safety_hor.png)

If a location (coloured green in the graphic above) is safe, everything is fine. If not, the plugin starts to loop through the surrounding blocks to find a safe location inside the given margins. At first, the plugin will loop through blocks that surround the location horizontally (coloured red in the graphic). If no safe location can be found, it will loop through the blocks that are directly next to those that were searched before (coloured yellow in the graphic). This continues as long as a safe location is found or the `searchRadius` is reached. In the graphic, the `searchRadius` would be 2.

![Location Safety (Vertically) ](http://dev.bukkit.org/media/images/52/952/mywarp_location-safety_ver.png)

If this happens, the plugin will start to search using the same method on level above and afterwards one level below the original warp location (these levels are coloured red in the graphic), than two levels above etc. This continues as long as a safe location is found or the `verticalTolerance` is reached. In the graphic the `verticalTolerance` would be 2.

If the plugin has looped through all the blocks inside these margin and did not find a safe location, user will not be teleported but receive a message.