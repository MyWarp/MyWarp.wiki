If you ran multiple worlds side by side, you may want to stop users from warping from one world to an other. Maybe you even want allow your users warping in and to world 1 and world2, but disallow warping to world3. With MyWarp you can do all that.

## Setup and Permissions
To use MyWarps world access feature, you need to enable it in the config-file - just set
`controlWorldAccess` to `true`. Since the world access feature relies on permissions, you will need to set them up or MyWarp will block every /warp and became useless.

You can allow warping to warps in one special world, warping inside but not across worlds and warping across all worlds.

|permission|description|
|----|----|
|mywarp.warp.world.[WORLDNAME]|Allows players to use warps in the given world. The worldname is **case sensitive**.
|mywarp.warp.world.currentworld|Allows players to use warps inside their current world, but not warps in other worlds.
|mywarp.warp.world.*|Allows players to warp to all worlds.

Please note that users, even those with `mywarp.admin.*` permission, will not see warps in worlds they can not access from their current location when listing or searching warps.

## Example
Users may use warps in worlds called _sky-city_ and _CASTLE-LAND_, but not in world _Nether_ - they will not even see warps in _Nether_ when listing or searching warps. Once they are in _Nether_ they can use all warps inside that world and also warp to _sky-city_ and _CASTLE-LAND_.  

    permissions:
      - mywarp.warp.world.sky-city
      - mywarp.warp.world.CASTLE-LAND
      - mywarp.warp.world.currentworld

**Attention**: the actual syntax depends on the permission plugin you are using!