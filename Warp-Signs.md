Physical interactions with the world is what Minecraft is all about. That is why signs can be used to teleport players to warps. You can either have simple signs that are clicked by players, or you can connect signs with buttons, levers and pressure plates and so warping becomes literally as simple as pressing a button.

Unlike other plugins, MyWarp detects warp signs automatically upon the interaction in the world. They are never saved to a database, which makes the whole process much smoother, does not waste performance for the database and avoids several problems, like tracking removal of warp signs.

## Setup
You enable or disable warp signs completely in the configiguration file. They are enabled by default:

    warpSigns:
      enabled: true
      identifiers:
      - MyWarp
      - Warp

* `enabled` controls if warp signs are enabled
* `identifiers` here you can set the identifiers that are used to identify a warp sign. This means, if a a sign has one of those words in the second line enclosed in brackets (e.g. `[MyWarp]`), MyWarp threats the sign as warp sign. Identifiers are case-insensitive.

## Permissions
The system itself is controlled entirely via permissions:

|permission|description|
|----|----|
|mywarp.warp.sign.create|Allows to create a warp sign to warps a user owns
|mywarp.warp.sign.create.all|Allows to create a warp sign to every warp a user can access
|mywarp.warp.sign.use|Allows to use a warp sign

## Create Warp Signs
To create a warp sign, all you need to do is place a sign and write `[MyWarp]` in the **second**, and the name of the warp in the **third** line. MyWarp will detect if the warp exists and if you have the rights to create a warp sign to it. If not the sign will be dropped and you will get an information.

If the warp sign could be created, users can right-click the sign and are teleported to the warp immediately, as long as they can access the warp (either the warp is public or they are invited).

Note that warmups and cooldowns do not apply for warp signs.

## Create Physical Warp Signs
In order to use, buttons, levers or pressure plates to warp, you will first need to create a normal warp sign as described above and than place the button, lever or pressure plate at the right position behind or above the sign:

|Levers Or Buttons|Pressure Plates|
|----|----|
|For buttons and levers, the sign needs to be placed on the back of the block with the button/lever, so both are facing each other:|For pressure plates, the sign needs to be placed directly under the block with the pressure plate on it. Facing does not matter here.|
|![Lever Example](http://dev.bukkit.org/media/images/48/876/mywarp_signwarps_lever.png) | ![Pressure Plate Example](http://dev.bukkit.org/media/images/48/877/mywarp_signwarps_pressureplate.png)