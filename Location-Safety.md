While warps will (nearly) always point to a safe location when they are created, this may change later on. Because of that, MyWarp contains a safety check that will check the warps just before a players is teleported. If a warp is unsafe, it tries to find a safe location close to it, informs the user and teleports him there.

The system is completely optional, but enabled by default.

## Configuration
    warpSafety:
      enabled: true
      searchRadius: 5
      teleportHorses: true
      teleportLeashed: false

* `enabled` controls if the system is enabled - if not, a warp's safety is not checked at all,
* `searchRadius` the radius around a location in blocks in which a safe location should be searched (see below for a more detailed explanation),
* `teleportHorses` whether horses used by the teleported player should be teleported too,
* `teleportLeashed` whether entities leashed by the teleported player should be teleported too.

**Attention:** Do not set the `searchRadius` to high - intensive usage might lag or (for really big numbers) even crash the server. The default value is normally fine.

## How The Check Works
The algorithm loops through surrounding blocks from a starting point (the original and unsafe location of the warp) to find a safe location. It will stop only if it finds a safe location or it has checked all locations within the given boundaries. If the later happens, MyWarp will not teleport the user, but send them an error message.

The boundary can be imagined as a cube centred at the warp's location. The cube's side length is twice the `searchRadius` plus 1 (the block of the warp). When searching through those blocks, MyWarp starts with the blocks close to the centre (imagine the tiniest cube possible), than the blocks beneath them and so one.